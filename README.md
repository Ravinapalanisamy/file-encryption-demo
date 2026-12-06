File Encryption Using AES-256

1. About This Project

This project demonstrates file encryption and decryption using GPG in Kali Linux.

2. Tools Used

- Oracle VirtualBox
- Kali Linux
- GPG (GNU Privacy Guard)

3. What I Did

1. Created a sample text file.
2. Encrypted the file using AES-256.
3. Generated an encrypted ".gpg" file.
4. Decrypted the encrypted file.
5. Verified the original file.

4. Commands Used

mkdir linkedin-security
cd linkedin-security

echo "This is my file encryption demonstration" > sample.txt

gpg --symmetric --cipher-algo AES256 sample.txt

ls -l

gpg --decrypt sample.txt.gpg > decrypted.txt

cmp sample.txt decrypted.txt

5. How to See the Results

- "sample.txt" – Original file.
- "sample.txt.gpg" – Encrypted file.
- "decrypted.txt" – Decrypted file.

6. What I Learned

- Basics of file encryption.
- AES-256 encryption.
- File decryption using GPG.
- Importance of data confidentiality.

7. Conclusion

Successfully completed a basic file encryption and decryption practical exercise using Kali Linux.
