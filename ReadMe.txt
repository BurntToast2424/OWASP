1-2.
Original would allow anyone to view account details if they had the account id.
My fix denies access if unauthorized.
https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/

3-4.
Original fails to salt hash.
My fix adds salt.
https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/

5.
Original allows SQL injection.
My fix uses PreparedStatement to avoid this.
https://owasp.org/Top10/2025/A05_2025-Injection/

6.
Similar situation, but will NoSQL injection.
My fix uses typecasting to avoid this.
https://owasp.org/Top10/2025/A05_2025-Injection/

7.
Original does not validate you own the email or account.
My fix uses a reset_token to authenticate the user.
https://owasp.org/Top10/2025/A06_2025-Insecure_Design/

8.
Original relies on the website not being comprimized.
My fix verifies the script never changes via hash.
https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/

9.
Original would allow any url to be passed through, including to internal systems.
My fix forces any request to be from the allowed domain.
https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/

10.
Original does not store password as a hash.
My fix compares stored hash with hashed input password.
https://owasp.org/Top10/2025/A06_2025-Insecure_Design/