| Generic |     |
| :------ | --- |
| logfile |
| pidfile |
| listen_addr |
| listen_port |
| unix_socket_dir |
| unix_socket_mode |
| unix_socket_group |
| user | system user to change to after startup |
| auth_file |
| auth_hba_file |
| auth_type |
| auth_query |
| max_client_conn | global.max_frontend_connections |
| max_db_connections |
| max_user_connections |
| pool_mode |
| default_pool_size |
| min_pool_size | pool.max_idle_conns |
| reserve_pool_size |
| reserve_pool_timeout |
| server_round_robin |
| ignore_startup_parameters |
| disable_pqexec |
| application_name_add_host |
| conffile |
| service_name | win32 |
| job_name | win32 |


| Log  |     |
| :--- | --- |
| syslog |
| syslog_ident |
| syslog_facility |
| log_connections |
| log_disconnections |
| log_pooler_errors |
| stats_period |
| verbose |

| Console |     |
| :------ | --- |
| admin_users |
| stats_users |

| Connection |     |
| :--------- | --- |
| server_reset_query | pool.reset_query |
| server_reset_query_always |
| server_check_delay | pool.keepalive |
| server_check_query |
| server_lifetime | pool.lifetime |
| server_idle_timeout | pool.idle_timeout |
| server_connect_timeout |
| server_login_retry |
| client_login_timeout |
| autodb_idle_timeout |
| dns_max_ttl |
| dns_nxdomain_ttl |
| dns_zone_check_period |

| TLS  |     |
| :--- | --- |
| client_tls_sslmode |
| client_tls_key_file |
| client_tls_cert_file |
| client_tls_ca_file |
| client_tls_protocols |
| client_tls_ciphers |
| client_tls_ecdhcurve |
| client_tls_dheparams |
| server_tls_sslmode |
| server_tls_ca_file |
| server_tls_key_file |
| server_tls_cert_file |
| server_tls_protocols |
| server_tls_ciphers |

| Dangerous |     |
| :-------- | --- |
| query_timeout | long-running queries are cancelled |
| query_wait_timeout | drop client when server isn't available |
| client_idle_timeout | unused clients are closed |
| idle_transaction_timeout |

| Low-level |     |
| :-------- | --- |
| pkt_buf |
| max_packet_size |
| listen_backlog |
| sbuf_loopcnt |
| suspend_timeout |
| tcp_defer_accept |
| tcp_socket_buffer |
| tcp_keepalive |
| tcp_keepcnt |
| tcp_keepidle |
| tcp_keepintvl |

| [databases] |     |
| :---------- | --- |
| dbname |
| host |
| port |
| user |
| password |
| auth_user |
| pool_size | pool.max_open_conns |
| connect_query |
| pool_mode |
| max_db_connections | limit total server conns underneath this config |
| client_encoding |
| datestyle |
| timezone |

| [users] |     |
| :------ | --- |
| pool_mode |