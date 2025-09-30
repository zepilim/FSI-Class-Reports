# Work realized in weeks #2 & #3

## Identification

- **CVE-ID**: CVE-2025-9992
- **Base Score**: CVSS3.1 6.4
- It affects the Ghost Kit - Page Builder Blocks, Motion Effects & Extensions plugin for WordPress, making it vulnerable to Stored Cross-Site Scripting.
- Exploitation allows injection and execution of malicious scripts on web pages, only requiring authentication with minimum Contributor-level privileges.

## Cataloging

- **Discovered** and disclosed on September 18, 2025;
- Identified by **security@wordfence.com**, a company specialized in WordPress security;
- The flaw results from inadequate input sanitization and output escaping in the custom JS field;
- Classified as high severity vulnerability due to persistent attack potential;
- No information available about an associated bug bounty program.

## Exploit

- The vulnerability allows injection of arbitrary JavaScript through the **custom JS field** with minimal input validation;
- Requires only Contributor-level WordPress credentials for exploitation;
- Malicious code is **permanently** stored in the database (Stored XSS) and executes automatically when users access the compromised page;
- The persistent nature makes it significantly more dangerous than reflected XSS attacks.

## Attacks

- No documented reports of large-scale attacks to date;
- Potential attack vectors include session theft, credential harvesting, defacement, malware distribution, and phishing campaigns;
- The fix is available in Ghost Kit version 3.4.4 or higher - immediate update recommended;
- Additional security measures include auditing existing pages for malicious code, implementing Content Security Policy (CSP), and reviewing Contributor-level account privileges.
- Code snippet where the problem was:
```js
/**
* Add custom JS capability data to global variables (admin only).
*
* @param array $global_data Global data array.
* @return array Modified global data array.
*/
public function add_custom_js_capability_data( $global_data ) {
    // Only add this data in admin context to prevent exposing it to frontend.
    if ( is_admin() ) {
        $global_data['canEditCustomJS']         = $this->can_edit_custom_js_simple();
        $global_data['canEditGlobalCustomCode'] = $this->can_edit_global_custom_code_permission();
    }

    return $global_data;
}
```

### Sources

- https://www.cve.org/CVERecord?id=CVE-2025-9992
- https://secalerts.co/vulnerability/CVE-2025-9992 
- https://plugins.trac.wordpress.org/changeset/3359701/ghostkit/trunk/gutenberg/plugins/custom-code/index.php?old=3037555&old_path=ghostkit%2Ftrunk%2Fgutenberg%2Fplugins%2Fcustom-code%2Findex.php


