TODO:
- Collect all existing resources here
- (short) explaination of the interface (May exists somewhere and has to be moved here)

Other:
- List of notes
    - Do not call "whoami" in the server. This would be a door for CSRF-attacks, since we use tokens over sessions. An attacker makes a request to a server (only with a refreshId-cookie). Then the server will make a call to the auth-server to get a new token.
    - Use tokens over sessions.