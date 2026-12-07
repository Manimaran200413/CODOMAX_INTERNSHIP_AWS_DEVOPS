# Module 01 -- Website Deployment Using AWS EC2, S3, IAM and PuTTY

## Project overview

This project demonstrates a basic website deployment on an Amazon Linux
2023 EC2 instance. PuTTY was used to connect to the Linux server over
SSH. Website files (`index.html`, `style.css`, and `script.js`) were
stored in an Amazon S3 bucket and synchronized from S3 to the EC2 web
root. An IAM role named `ec2-s3-role` was created for EC2-to-S3 access.

**Internship task:** Codomax Digital Solutions -- Module 01: Deploy a
Website Using AWS\
**AWS Region shown in evidence:** Asia Pacific (Mumbai), `ap-south-1`\
**EC2 instance type shown:** `t3.micro`\
**Operating system shown:** Amazon Linux 2023\
**S3 bucket shown:** `static-bucket12311111`\
**Web server shown:** Apache HTTP Server (`httpd`)\
**Connection tool:** PuTTY (SSH)\
**Website test address shown:** `http://15.252.237.59` (public IPv4
address visible in the supplied screenshot; it may change if the
instance is stopped and restarted without an Elastic IP).

## Architecture

``` text
Developer / Administrator
        |
        | SSH (TCP 22) using PuTTY and private key
        v
Amazon EC2 – Amazon Linux 2023
        |
        | AWS CLI: aws s3 sync
        | Uses EC2 instance role for AWS credentials
        v
Amazon S3 – static-bucket12311111
        |
        | Downloads website objects to /var/www/html/
        v
Apache HTTP Server (httpd) on EC2
        |
        | HTTP (TCP 80)
        v
User's Web Browser
        |
        v
Deployed Website
```

IAM is an authorization layer, not a network hop. The `ec2-s3-role`
instance role supplies temporary AWS permissions to the EC2 instance so
that the AWS CLI can access the S3 bucket without storing long-lived
access keys on the server.

## AWS resources and tools

  -----------------------------------------------------------------------
  Component                           Purpose / evidence
  ----------------------------------- -----------------------------------
  Amazon EC2                          Linux virtual machine hosting the
                                      website; screenshot shows a running
                                      `t3.micro` instance.

  Amazon Linux 2023                   Operating system displayed in the
                                      SSH terminal.

  Amazon S3                           Stores `index.html`, `script.js`,
                                      and `style.css` in
                                      `static-bucket12311111`.

  AWS IAM                             Role `ec2-s3-role` was created and
                                      shown in the EC2 role-selection
                                      screen.

  PuTTY                               SSH client used to access the EC2
                                      instance.

  AWS CLI                             Used to list and synchronize S3
                                      objects from the EC2 terminal.

  Apache HTTP Server                  Browser screenshot displays the
                                      Apache "It works!" test page;
                                      another screenshot displays the
                                      portfolio website.

  Security Group                      EC2 network access must permit SSH
                                      from the administrator's IP and
                                      HTTP from intended visitors. Verify
                                      the actual rules in the EC2 console
                                      before documenting exact source
                                      ranges.
  -----------------------------------------------------------------------

## Implementation steps

### 1. Launch and verify the EC2 instance

-   Launch an EC2 instance in the Mumbai region (`ap-south-1`).
-   The supplied screenshot shows instance type `t3.micro` and state
    `Running`.
-   The instance name visible in the console is
    `static-website-hosting`.
-   Confirm the instance status checks pass before relying on it.

### 2. Connect using PuTTY

-   Open PuTTY and configure the EC2 public IPv4 address or public DNS
    as the host.
-   Use SSH on port `22`.
-   Authenticate with the private key corresponding to the EC2 key pair
    (PuTTY may use a `.ppk` key).
-   The terminal evidence shows login as `ec2-user` on Amazon Linux
    2023.

**Security note:** Keep the private key private. Never upload `.pem` or
`.ppk` files to GitHub.

### 3. Create the S3 bucket and upload website files

The S3 console screenshot shows bucket `static-bucket12311111`
containing:

-   `index.html`
-   `script.js`
-   `style.css`

These are the website's HTML, JavaScript, and CSS assets.

### 4. Create and attach an IAM role for EC2

-   An IAM role named `ec2-s3-role` is shown as successfully created.
-   The EC2 "Modify IAM role" screen shows this role as an available
    option.
-   The later successful S3 synchronization indicates that the instance
    had working AWS credentials/permissions at that point.

**Recommended least-privilege configuration:** Trust the EC2 service
(`ec2.amazonaws.com`) and grant only the required S3 actions on the
intended bucket and objects. For a download-only workflow, the policy
typically needs `s3:ListBucket` on the bucket and `s3:GetObject` on its
objects. Do not grant broad `s3:*` permissions unless there is a
documented requirement. Verify the actual attached policy in IAM before
claiming its exact permissions.

### 5. Synchronize S3 files to the EC2 web root

The terminal screenshot shows the following command:

``` bash
aws s3 sync s3://static-bucket12311111 /var/www/html/
```

The terminal output confirms downloads of:

-   `index.html`
-   `script.js`
-   `style.css`

This copies the S3 website objects into the Apache document root at
`/var/www/html/`.

The screenshot also shows an earlier `aws s3 ls` attempt returning a
`NoCredentials` error. After the IAM role setup, the S3 sync command
completed and downloaded the files. This is useful troubleshooting
evidence: EC2 needs an attached IAM role with suitable permissions for
AWS CLI access.

### 6. Verify the web server and website

-   The supplied browser evidence first shows the Apache "It works!"
    test page at the EC2 public IP.
-   Another supplied browser screenshot shows the portfolio website at
    the same displayed IP.
-   This demonstrates that the EC2-hosted web server responded to
    browser requests.

The browser labels the address "Not secure" and uses `http://`, so the
supplied evidence demonstrates HTTP, not HTTPS. HTTPS would require an
additional TLS configuration, such as a domain and certificate.

## Network and security considerations

Check the EC2 security group and use only the required inbound rules:

  ------------------------------------------------------------------------
  Purpose          Protocol                          Port Recommended
                                                          source
  ---------------- ---------------- --------------------- ----------------
  SSH              TCP                                 22 Your current
  administration                                          public IP only

  Website access   TCP                                 80 `0.0.0.0/0` only
                                                          if the website
                                                          is intended to
                                                          be publicly
                                                          accessible

  HTTPS (if        TCP                                443 `0.0.0.0/0` for
  configured)                                             a public HTTPS
                                                          website
  ------------------------------------------------------------------------

The supplied screenshots do not show the actual security-group inbound
rules. Confirm these in the EC2 console rather than assuming they were
configured exactly as recommended.

Additional precautions: - Do not store AWS access keys on the EC2
instance when an IAM instance role can be used. - Do not expose SSH to
the entire internet. - Keep private key files and account credentials
out of the repository. - Restrict IAM permissions to the required S3
bucket and actions. - Stop or terminate test resources when no longer
needed, while checking for separately billable storage and other
resources.

## Troubleshooting observed

### AWS CLI reported `NoCredentials`

The screenshot shows `aws s3 ls` failing with a `NoCredentials` message.
The EC2 instance needs an attached IAM role that grants the required S3
permissions. After the role configuration, the shown `aws s3 sync`
command downloaded the three website files.

Useful checks:

``` bash
aws sts get-caller-identity
aws s3 ls s3://static-bucket12311111
```

If these fail, verify that the IAM role is attached to the correct EC2
instance, its trust relationship allows EC2 to assume it, and its policy
grants the required bucket/object actions.

### Website does not update

Run the sync command again after uploading updated files:

``` bash
aws s3 sync ./website s3://static-bucket12311111
aws s3 sync s3://static-bucket12311111 /var/www/html/
```

The first command is only applicable if the local `./website` folder
exists on the machine where the AWS CLI is run and the identity has
upload permissions. The second command is the S3-to-EC2 download
direction shown in the supplied evidence.

## Evidence screenshots

The screenshots below are supplied project evidence, in the order used
in this report.

1.  EC2 instance running -- `screenshots/01-ec2-instance-running.webp`
2.  Apache default test page --
    `screenshots/02-apache-default-page.webp`
3.  PuTTY SSH session -- `screenshots/03-putty-ssh-session.webp`
4.  S3 bucket website objects -- `screenshots/04-s3-bucket-objects.webp`
5.  IAM role created -- `screenshots/05-iam-role-created.webp`
6.  EC2 IAM role selection --
    `screenshots/06-attach-iam-role-screen.webp`
7.  S3 synchronization from EC2 --
    `screenshots/07-s3-sync-from-ec2.webp`
8.  Portfolio website displayed in browser --
    `screenshots/08-deployed-portfolio-website.webp`

## Outcome

The supplied evidence shows a running Amazon Linux 2023 EC2 instance, an
S3 bucket containing the website files, creation of an EC2 IAM role, a
PuTTY SSH session, successful S3-to-EC2 synchronization of the
HTML/CSS/JavaScript files, and browser access to the EC2-hosted website.

## Learning outcomes

-   Launched and inspected an EC2 Linux instance.
-   Connected to a Linux server using PuTTY and SSH.
-   Stored static website assets in Amazon S3.
-   Created an IAM role for EC2 service access.
-   Used AWS CLI to synchronize S3 objects to an EC2 web directory.
-   Verified web-server output in a browser.
-   Diagnosed an AWS CLI credentials error and understood the role of
    IAM instance profiles.

## Further improvements (optional)

-   Configure HTTPS with a domain name and TLS certificate.
-   Use a custom least-privilege IAM policy and verify it in the
    console.
-   Automate deployment with a script or CI/CD pipeline.
-   Add monitoring and a cost budget.
-   Consider CloudFront in front of S3 or an application origin when
    global content delivery is required.

------------------------------------------------------------------------

**Author:** Manimaran P G\
**Project:** Codomax Digital Solutions -- Module 01\
**Technology stack:** AWS EC2, Amazon S3, AWS IAM, Amazon Linux 2023,
PuTTY, AWS CLI, Apache HTTP Server
