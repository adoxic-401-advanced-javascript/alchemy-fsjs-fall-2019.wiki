Json web tokens are often encrypted bits of information that are often used to user auth and other secure information sending. Json web tokens contain three parts a header, payload, and signature.

Headers typically include the type of token JWT and the signing algorithm being used.
Payloads contain information about the user like if they have admin status and what things they are authorized to see.
Signatures are used for validation to make sure that the message hasn't been tampered with along the way this is what is used to make messages more secure.