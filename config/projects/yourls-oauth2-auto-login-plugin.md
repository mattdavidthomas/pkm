## Auto-Login via Reverse Proxy Header 
```
<?php
/*
Plugin Name: Reverse Proxy Auth Bypass
Description: Auto-logs in users authenticated by an upstream OAuth2 proxy.
Version: 1.0
*/

if( !defined( 'YOURLS_ABSPATH' ) ) die();

yourls_add_filter( 'shunt_is_valid_user', 'proxy_auth_bypass' );

function proxy_auth_bypass() {
    // Replace HTTP_X_FORWARDED_USER with the header your proxy injects (e.g., HTTP_REMOTE_USER or HTTP_CF_ACCESS_AUTHENTICATED_USER_EMAIL)
    if ( !empty( $_SERVER['HTTP_X_FORWARDED_USER'] ) ) {
        yourls_set_user( $_SERVER['HTTP_X_FORWARDED_USER'] );
        return true;
    }
    return null; // Fall back to normal login if header is missing
}
```