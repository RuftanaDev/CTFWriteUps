# Caesar

**Category:** Cryptography  
**Platform:** picoCTF  
**Difficulty:** Medium  
**Tools Used:** cryptii.com, terminal  
**Date:** 2026-03-15
**Time:** 16:47

---

## Challenge Description
> Decrypt this message.

---

## Initial Analysis

The challenge name **"Caesar"** strongly suggested that the encryption used was a **Caesar cipher**, a simple substitution cipher where each letter is shifted by a fixed number.

---

## Investigation

After downloading the provided file, the contents were viewed using the terminal:

cat x.txt
The output looked like shifted text, which confirmed that it was likely a Caesar cipher.

---

## Decrypting the Cipher

To decode the message:

Copy the encrypted text.

Paste it into an online Caesar cipher decoder.

Try different shift values.

Using shift 11 revealed readable text containing the flag.

---

## Flag

picoCTF{crossingtherubiconmiazexly}

---

## Lessons Learned

Challenge names often hint at the type of cryptography used.

Caesar ciphers are simple substitution ciphers where letters shift by a fixed value.

Tools that brute-force shifts can quickly reveal the plaintext.

---

## References

Caesar Cipher explanation
Online cipher tools