ECB works on fixed length blocks, if the length of the plain text is not a multiple, the rest of the block gets filled with the beginning of it (looping) as such:  
Block Size: 16 Bytes (16 characters)  
Plain text before padding: `abcdefghijklmno` (15 characters, missing 1)  
Plain text after padding: `abcdefghijklmnoa` (16 characters)

So if you get see the resulting cyphertext and you have a secret at the beginning of the string such as `SECRET`, from a plan text such as `AAAA` you'd get:  
`SECRETAAAASECRE`

Going step by step, you can first ask for the cyphertext of `AAAAAAAA` (which would become `SECRETAAAAAAAAS` but you would not know that S since it's added by the server), then try all characters at the end of `AAAAAAAA` such as `AAAAAAAAA`, `AAAAAAAAB`, `AAAAAAAAC`... and once you get to `AAAAAAAAS` the cyphertext would match and you know that the secret starts with S.  
Then ask for one less letter `AAAAAAA` and the server will encrypt `SECRETAAAAAAASE`, start trying `AAAAAAASA`, `AAAAAAASB` ... and match again, so on until you leak the secret.