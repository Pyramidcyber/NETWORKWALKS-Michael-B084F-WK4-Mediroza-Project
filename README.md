PENETRATION TESTING PROJECT REPORT

Web Application Security Assessment

Institution: NetworkWalks
Batch: B082
Week: 4
Project: Web Application Penetration Testing
Target: Confidential (Identity Hidden)
Classification: Educational Use – Confidential

---

1. Introduction

This project involved performing a penetration test on a hospital website to identify possible security weaknesses.

The main aim was to find out whether unauthorized users could access protected information through weaknesses in the website.

The assessment focused on the login system, password-protected documents, file information, and database backups.

The project was completed in four main stages: initial access, password testing, further investigation, and report preparation.

2. Project Objectives

The main objectives were:

1. To identify hidden directories on the website.
2. To test the security of the login system.
3. To identify possible SQL injection vulnerabilities.
4. To test the strength of password-protected PDF files.
5. To examine file metadata for exposed information.
6. To check whether database backups were publicly accessible.
7. To suggest ways of improving website security.

3. Tools Used

The following tools were used during the project:

Tool| Purpose
cURL| Website reconnaissance
Web Browser| Testing the login page
Hash Calculator| Extracting PDF password hashes
Password Cracker| Testing PDF password strength
JTR Wordlist| Testing additional password combinations
qpdf| Unlocking authorized PDF test files
ExifTool| Examining file metadata
wget| Downloading test files
ChatGPT| Organizing database information into readable tables

4. Project Methodology

The project was divided into four milestones.

4.1 Milestone One: Initial Access

The first stage involved investigating the website and testing its login system.

Step 1: Reconnaissance

The robots.txt file was examined using cURL to identify directories that were not listed for search engines.

Several hidden directories were discovered, including areas related to users, staff, and old website files.

Step 2: Login Page Discovery

One of the discovered directories contained a login page. This page was selected for security testing.

Step 3: Username Enumeration

Different usernames were tested.

The website displayed different error messages depending on whether a username existed.

This revealed a username enumeration vulnerability.

Step 4: SQL Injection Testing

A special character was entered into the username field.

The website returned a database error, indicating that user input was not being handled securely.

Further authorized testing confirmed that the weakness could be used to bypass the login system.

Step 5: Accessing Documents

After gaining access to the test portal, three password-protected PDF documents were discovered and downloaded.

Result: The first milestone demonstrated weaknesses in the login system and unauthorized access to protected documents.

4.2 Milestone Two: PDF Password Testing

The second stage involved testing the strength of the passwords protecting the downloaded PDF documents.

Step 1: Hash Extraction

A hash calculator was used to extract password hashes from the PDF documents.

These hashes were then used during password testing.

Step 2: Testing the First Two Documents

A built-in wordlist was used to test the passwords.

Both documents were successfully unlocked, showing that their passwords were weak.

Step 3: Testing the Third Document

The built-in wordlist did not find the third password.

A larger JTR wordlist was then used, and the password was successfully recovered.

Step 4: Unlocking the Document

The qpdf tool was used to create an unlocked copy of the third document.

This allowed further examination of its file information.

Result: All three PDF documents were successfully unlocked, demonstrating the importance of strong passwords.

4.3 Milestone Three: Further Investigation

The third stage involved examining the documents and investigating information discovered during reconnaissance.

Step 1: Metadata Examination

ExifTool was used to examine the metadata of the unlocked PDF document.

The metadata contained information about the document's author and a comment referring to an old database backup.

Step 2: Connecting the Information

The earlier reconnaissance findings were compared with the information found in the PDF metadata.

This helped identify a potentially exposed backup directory.

Step 3: Directory Investigation

Further examination revealed that the directory allowed users to view its contents without proper access restrictions.

An old database backup was discovered.

Step 4: Database Examination

The database backup was downloaded for the authorized educational exercise and examined.

It contained sensitive organizational information, including employee and shareholder records.

The information was organized into readable tables for easier examination.

Result: The third milestone revealed that confidential organizational information could be exposed through an improperly protected database backup.

4.4 Milestone Four: Security Report

The final stage involved documenting the weaknesses discovered during the assessment.

Seven security findings were identified and grouped according to their risk levels.

5. Vulnerabilities Identified

No.| Vulnerability| Risk Level
1| Username enumeration| Medium
2| SQL injection and login bypass| Critical
3| Unauthorized access to protected documents| High
4| Weak PDF passwords| High
5| Sensitive information exposed through metadata| Medium
6| Publicly accessible backup directory| Critical
7| Exposure of confidential database information| Critical

5.1 Critical Vulnerabilities

SQL Injection

The login system did not properly handle user input, allowing the authentication process to be bypassed.

Exposed Database Backup

An old database backup was stored in a publicly accessible directory.

Confidential Information Exposure

The exposed backup contained sensitive organizational records that should have been protected.

5.2 High-Risk Vulnerabilities

Unauthorized Document Access

Protected PDF documents could be accessed after the login weakness was exploited.

Weak PDF Passwords

The passwords protecting the documents were successfully recovered using wordlists.

5.3 Medium-Risk Vulnerabilities

Username Enumeration

The website revealed whether usernames existed through different login error messages.

Metadata Exposure

The PDF document contained information that revealed internal organizational details.

6. Recommendations

The following improvements are recommended:

1. Improve Login Security

The website should display the same error message for incorrect usernames and passwords.

2. Prevent SQL Injection

Developers should use prepared statements and parameterized queries instead of directly placing user input into database queries.

3. Protect Documents

Important documents should be stored in secure locations and accessed only by authorized users.

4. Use Strong Passwords

Documents should be protected using strong and unique passwords.

5. Remove Sensitive Metadata

Unnecessary information should be removed from documents before they are shared.

6. Protect Database Backups

Database backups should not be stored in public website directories. Directory listing should also be disabled.

7. Protect Confidential Information

Sensitive employee and organizational records should be stored securely with proper access controls.

7. Lessons Learned

The project provided several important lessons:

1. Reconnaissance is important: Information collected at the beginning of an assessment can help identify other security weaknesses.
2. Authentication must be secure: Weak login systems can allow unauthorized access.
3. Passwords must be strong: Weak passwords can be recovered using password-testing tools.
4. Metadata matters: Documents can contain hidden information that reveals internal details.
5. Backups must be protected: Database backups should never be publicly accessible.
6. Security vulnerabilities can be connected: Several small weaknesses can combine to expose important information.

8. Conclusion

The penetration testing project successfully demonstrated how weaknesses in a website can expose confidential information.

A total of seven security vulnerabilities were identified. These included username enumeration, SQL injection, weak document passwords, metadata exposure, and publicly accessible database backups.

The most serious findings involved authentication bypass and the exposure of confidential database information.

The project improved practical knowledge of reconnaissance, SQL injection testing, password security, metadata analysis, and vulnerability reporting.

It also demonstrated the importance of protecting sensitive information through secure authentication, proper file management, strong passwords, and database access controls.

Implementing the recommended security measures would help reduce security risks and improve the overall protection of the website.

9. Ethical Considerations

This project was conducted for educational purposes using a target documented as authorized for testing.


