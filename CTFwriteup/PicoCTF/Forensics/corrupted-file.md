# Corrupted File

**Category:** Forensics  
**Platform:** picoCTF  
**Difficulty:** Easy  
**Tools Used:** xxd, hex editor
**Date** 2026-03-15   
**Time** 10:43

---

## Challenge Description
This file seems broken... or is it? Maybe a couple of bytes could make all the difference. Can you figure out how to bring it back to life?

---

## Initial Analysis

After downloading the provided file and inspecting it, it appeared to be intended as a **JPEG image**, but it could not be opened normally.

This suggested that the file might be **corrupted or missing important header bytes**.

---

## Investigation

Opening the file and examining its contents revealed that the **file header was incorrect**.

JPEG files always start with the hex signature:

FF D8


However, the file had **incorrect bytes at the beginning**, which prevented image viewers from recognizing the file format.

---

## Fixing the File

To repair the file:

1. Open the file in a **hex editor**.
2. Navigate to the **first two bytes** of the file.
3. Replace the corrupted bytes with the correct JPEG header: FF D8

4. Save the modified file.

---

## Result

After saving the corrected file, it was recognized as a **valid JPEG image**.

Opening the image revealed the flag.
picoCTF{r3st0r1ng_th3_by73s_efd8c6c0}

---

## Lessons Learned

- Many file formats rely on **magic bytes / file signatures**.
- If a file does not open correctly, checking the **header in a hex editor** can reveal corruption.
- JPEG files always begin with the hex signature `FF D8`.

---

## References

- JPEG File Signatures
- Hex editors for file analysis