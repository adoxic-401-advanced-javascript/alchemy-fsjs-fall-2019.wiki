1 Passwords should not be less that 8 characters long because it makes them easier to brute force crack them.  However you also always need to set an upper limit on password characters because otherwise it leaves you vulnerable to long password DOS attacks.  Also when setting a max character limit it is important to check if your hashing service has a character limit because this could cause passwords to fail.

2 Passwords should't have any character use limitations.  Special characters and white space characters should be included in order to have the strongest pass words possible.

3 Include password strength visualizations so that users know if they are using a weak password.

4 Use a api like https://haveibeenpwned.com/API/v2#PwnedPasswords to check for previously breached passwords that people may not know are compromised.