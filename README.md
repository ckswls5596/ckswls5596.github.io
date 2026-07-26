# ckswls5596.github.io
스위치원 과제전형 SQL 쿼리문

Query 1. Signup Funnel Analysis
-- Query 1. Signup Funnel Analysis

WITH session_steps AS (
    SELECT
        session_id,
        CAST(MIN(event_timestamp) AS DATE) AS cohort_date,

        MIN(CASE WHEN event_name = 'view_landing'
                 THEN event_timestamp END) AS ts_landing,

        MIN(CASE WHEN event_name = 'click_signup_method'
                 THEN event_timestamp END) AS ts_signup_method,

        MIN(CASE WHEN event_name = 'click_guest_browse'
                 THEN event_timestamp END) AS ts_guest_browse,

        MIN(CASE WHEN event_name = 'view_guest_feed'
                 THEN event_timestamp END) AS ts_guest_feed,

        MIN(CASE WHEN event_name = 'click_guest_signup_cta'
                 THEN event_timestamp END) AS ts_guest_signup_cta,

        MIN(CASE WHEN event_name = 'click_agree_terms'
                 THEN event_timestamp END) AS ts_agree_terms,

        MIN(CASE WHEN event_name = 'submit_profile'
                 THEN event_timestamp END) AS ts_submit_profile,

        MIN(CASE WHEN event_name = 'complete_signup'
                 THEN event_timestamp END) AS ts_complete_signup

    FROM AppEventLogs
    WHERE session_id IS NOT NULL
    GROUP BY session_id
),

classified_sessions AS (
    SELECT
        session_id,
        cohort_date,

        CASE
            WHEN ts_guest_browse IS NOT NULL
             AND (
                    ts_signup_method IS NULL
                    OR ts_guest_browse < ts_signup_method
                 )
                THEN 'guest_signup'
            ELSE 'direct_signup'
        END AS signup_path,

        ts_landing,
        ts_signup_method,
        ts_guest_browse,
        ts_guest_feed,
        ts_guest_signup_cta,
        ts_agree_terms,
        ts_submit_profile,
        ts_complete_signup

    FROM session_steps
),

funnel_flags AS (
    SELECT
        session_id,
        cohort_date,
        signup_path,

        CASE
            WHEN ts_landing IS NOT NULL
            THEN 1 ELSE 0
        END AS landing_flag,

        CASE
            WHEN signup_path = 'direct_signup'
             AND ts_signup_method IS NOT NULL
             AND ts_signup_method >= ts_landing
            THEN 1 ELSE 0
        END AS direct_method_flag,

        CASE
            WHEN signup_path = 'guest_signup'
             AND ts_guest_browse IS NOT NULL
             AND ts_guest_browse >= ts_landing
            THEN 1 ELSE 0
        END AS guest_browse_flag,

        CASE
            WHEN signup_path = 'guest_signup'
             AND ts_guest_feed IS NOT NULL
             AND ts_guest_feed >= ts_guest_browse
            THEN 1 ELSE 0
        END AS guest_feed_flag,

        CASE
            WHEN signup_path = 'guest_signup'
             AND ts_guest_signup_cta IS NOT NULL
             AND ts_guest_signup_cta >= ts_guest_feed
            THEN 1 ELSE 0
        END AS guest_cta_flag,

        CASE
            WHEN ts_agree_terms IS NOT NULL
             AND (
                    (signup_path = 'direct_signup'
                     AND ts_agree_terms >= ts_signup_method)
                 OR (signup_path = 'guest_signup'
                     AND ts_agree_terms >= ts_guest_signup_cta)
                 )
            THEN 1 ELSE 0
        END AS terms_flag,

        CASE
            WHEN ts_submit_profile IS NOT NULL
             AND ts_submit_profile >= ts_agree_terms
            THEN 1 ELSE 0
        END AS profile_flag,

        CASE
            WHEN ts_complete_signup IS NOT NULL
             AND ts_complete_signup >= ts_submit_profile
            THEN 1 ELSE 0
        END AS signup_complete_flag

    FROM classified_sessions
),

funnel_summary AS (
    SELECT
        cohort_date,
        signup_path,

        SUM(landing_flag) AS landing_users,
        SUM(direct_method_flag) AS direct_method_users,
        SUM(guest_browse_flag) AS guest_browse_users,
        SUM(guest_feed_flag) AS guest_feed_users,
        SUM(guest_cta_flag) AS guest_cta_users,
        SUM(terms_flag) AS terms_users,
        SUM(profile_flag) AS profile_users,
        SUM(signup_complete_flag) AS signup_complete_users

    FROM funnel_flags
    GROUP BY
        cohort_date,
        signup_path
)

SELECT
    cohort_date,
    signup_path,

    landing_users,
    direct_method_users,
    guest_browse_users,
    guest_feed_users,
    guest_cta_users,
    terms_users,
    profile_users,
    signup_complete_users,

    CASE
        WHEN signup_path = 'direct_signup'
         AND landing_users > 0
        THEN direct_method_users * 1.0 / landing_users
    END AS landing_to_method_rate,

    CASE
        WHEN signup_path = 'guest_signup'
         AND landing_users > 0
        THEN guest_browse_users * 1.0 / landing_users
    END AS landing_to_guest_browse_rate,

    CASE
        WHEN signup_path = 'guest_signup'
         AND guest_browse_users > 0
        THEN guest_feed_users * 1.0 / guest_browse_users
    END AS guest_browse_to_feed_rate,

    CASE
        WHEN signup_path = 'guest_signup'
         AND guest_feed_users > 0
        THEN guest_cta_users * 1.0 / guest_feed_users
    END AS guest_feed_to_cta_rate,

    CASE
        WHEN signup_path = 'direct_signup'
         AND direct_method_users > 0
        THEN terms_users * 1.0 / direct_method_users

        WHEN signup_path = 'guest_signup'
         AND guest_cta_users > 0
        THEN terms_users * 1.0 / guest_cta_users
    END AS previous_step_to_terms_rate,

    CASE
        WHEN terms_users > 0
        THEN profile_users * 1.0 / terms_users
    END AS terms_to_profile_rate,

    CASE
        WHEN profile_users > 0
        THEN signup_complete_users * 1.0 / profile_users
    END AS profile_to_signup_complete_rate,

    CASE
        WHEN landing_users > 0
        THEN signup_complete_users * 1.0 / landing_users
    END AS overall_signup_conversion_rate

FROM funnel_summary
ORDER BY
    cohort_date,
    signup_path;
Query 2. Onboarding Group D7/D30 Retention
-- Query 2. Onboarding Group D7/D30 Retention

WITH eligible_installs AS (
    SELECT
        install_id,
        user_id,
        install_timestamp,
        CAST(install_timestamp AS DATE) AS install_date,
        referrer_channel,
        device_os
    FROM InstallLogs
    WHERE sign_in = TRUE
      AND user_id IS NOT NULL
      AND install_timestamp < CURRENT_DATE - INTERVAL '30' DAY
),

onboarding_status AS (
    SELECT
        i.install_id,
        i.user_id,
        i.install_timestamp,
        i.install_date,
        i.referrer_channel,
        i.device_os,

        CASE
            WHEN MAX(
                    CASE
                        WHEN a.event_name = 'complete_onboarding'
                        THEN 1 ELSE 0
                    END
                 ) = 1
              OR MAX(
                    CASE
                        WHEN up.is_onboarding_completed = TRUE
                        THEN 1 ELSE 0
                    END
                 ) = 1
                THEN 'completed'

            WHEN MAX(
                    CASE
                        WHEN a.event_name = 'click_skip_onboarding'
                        THEN 1 ELSE 0
                    END
                 ) = 1
                THEN 'skipped'

            ELSE 'no_action'
        END AS onboarding_group

    FROM eligible_installs AS i

    LEFT JOIN UserProfiles AS up
        ON i.user_id = up.user_id

    LEFT JOIN AppEventLogs AS a
        ON i.user_id = a.user_id
       AND a.event_timestamp >= i.install_timestamp
       AND a.event_name IN (
            'complete_onboarding',
            'click_skip_onboarding'
       )

    GROUP BY
        i.install_id,
        i.user_id,
        i.install_timestamp,
        i.install_date,
        i.referrer_channel,
        i.device_os
),

retention_flags AS (
    SELECT
        o.install_id,
        o.user_id,
        o.install_date,
        o.referrer_channel,
        o.device_os,
        o.onboarding_group,

        MAX(
            CASE
                WHEN l.login_at >= o.install_timestamp + INTERVAL '7' DAY
                 AND l.login_at <  o.install_timestamp + INTERVAL '8' DAY
                THEN 1 ELSE 0
            END
        ) AS d7_retained,

        MAX(
            CASE
                WHEN l.login_at >= o.install_timestamp + INTERVAL '30' DAY
                 AND l.login_at <  o.install_timestamp + INTERVAL '31' DAY
                THEN 1 ELSE 0
            END
        ) AS d30_retained

    FROM onboarding_status AS o

    LEFT JOIN UserLoginLogs AS l
        ON o.user_id = l.user_id
       AND l.login_at >= o.install_timestamp
       AND l.login_at <  o.install_timestamp + INTERVAL '31' DAY

    GROUP BY
        o.install_id,
        o.user_id,
        o.install_timestamp,
        o.install_date,
        o.referrer_channel,
        o.device_os,
        o.onboarding_group
),

group_summary AS (
    SELECT
        install_date,
        onboarding_group,

        COUNT(*) AS user_count,
        AVG(d7_retained * 1.0) AS d7_retention,
        AVG(d30_retained * 1.0) AS d30_retention

    FROM retention_flags
    GROUP BY
        install_date,
        onboarding_group
)

SELECT
    install_date,
    onboarding_group,
    user_count,

    user_count * 1.0
        / SUM(user_count) OVER (
            PARTITION BY install_date
          ) AS group_share,

    d7_retention,
    d30_retention

FROM group_summary
ORDER BY
    install_date,
    onboarding_group;
