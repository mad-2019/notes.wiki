# Google dork useful syntaxes
* Important note: Read this [disclaimer](../disclaimer.md) before continue.

## Looking for published (confidential/sensitive) files on a domain:
site:example.com (filetype:pdf OR filetype:xls OR filetype:xlsx OR filetype:doc OR filetype:docx OR filetype:ppt OR filetype:pptx OR filetype:txt OR filetype:rtf OR filetype:odt OR filetype:ods OR filetype:odp OR filetype:env OR filetype:ini OR filetype:conf OR filetype:cfg OR filetype:xml OR filetype:json OR filetype:yaml OR filetype:yml OR filetype:log OR filetype:bak OR filetype:sql OR filetype:db OR filetype:htpasswd OR filetype:htaccess)
#### Important notes about filetypes used:
1. db: Low-Reliability. The generic .db extension can refer to many different database formats (binary or text-based). Google may only reliably index very simple, text-based ones. Worth include it in case text-based are found.
2. htpasswd, htaccess: Low-Reliability. These are configuration files that may be found, but their server purpose often involves permissions that prevent direct indexing. However, they are a vital search for OSINT and are worth including.
3.  Dedicated document formats (pdf, docx, xlsx, etc.) and the plain text/configuration files (txt, log, env, xml, json, sql, cfg), are powerful OSINT file types as Google is built to read the content within these formats.

## Identifying Exposed Directories and Portals:
* Open Directories/File Listings:
    - intitle:"index of" "parent directory"
    - intitle:"index of" +passwd (Searches for directories containing files with "passwd" in the name/content)
* Administrative or Login Portals:
    - intitle:"Login" inurl:admin
    - inurl:admin.php OR inurl:signin.php intitle:"portal"

## Identifying sensitive files and credentials:
* Exposed Credentials in Log/Config Files:
    - filetype:log intext:"password" OR intext:"user:pass"
    - filetype:env intext:"DB_PASSWORD" site:domain.com (Replace domain.com with your target)
    - inurl:config filetype:xml intext:password
* Leaked Databases or Backup Files:
    - filetype:sql "password" OR "user_pass"
    - intitle:"index of" ("passwords.txt" OR "leaked-passwords.csv" OR "secrets.txt") -git -github
* Confidential Documents on Amazon S3 Buckets:
    - site:s3.amazonaws.com confidential OR "top secret"

## Identifying secrets in code repositories:
* Git-Hub: site:github.com "company-name" (intext:"db_password" OR intext:"API_KEY" OR filename:.env OR filename:config.yml)
* GitLab/Bitbucket: site:gitlab.com "company-name" (intext:"db_password" OR intext:"API_KEY" OR filename:.env OR filename:config.yml)

## Identifying Sensitive Files and Data Dumps:
* Log Files: filetype:log "company-name" (intext:password OR intext:error)
* Database dumps: filetype:sql "company-name" (intext:"INSERT INTO" OR intext:"CREATE TABLE")
* Backup/Temp Files: filetype:bak "company-name" (filetype:tar OR filetype:zip)
* HTAccess/HTPasswd: filetype:htpasswd "company-name"

## Targeted audit with the most likely places a secret would be named
* "company-name" (site:github.com | site:gitlab.com | site:documenter.getpostman.com) (intext:password OR intext:token OR intext:secret_key OR filename:.env)

