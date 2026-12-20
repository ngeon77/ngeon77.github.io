---
layout: default
title: Integrity Checking in Linux
---

# Integrity Checking in Linux

> **ผู้จัดทำ:** Ngeon (ngeon77)
> **Student ID:** (ใส่รหัสนักศึกษา)

## วัตถุประสงค์

ทดลองตรวจสอบความถูกต้องของไฟล์ (Integrity) ด้วยค่า Hash แบบ SHA-256 บน Linux เพื่อดูว่าเมื่อเนื้อหาไฟล์เปลี่ยนไป ค่า Hash จะเปลี่ยนตามไปด้วย

## ขั้นตอนการทดลอง

1. **สร้างไฟล์ก่อน**

   ```
   echo KUSRC > ngeon.txt
   ```

2. **แสดง content ของไฟล์**

   ```
   cat ngeon.txt
   # Output: KUSRC
   ```

3. **ตรวจสอบค่า Hash (ก่อนแก้ไข)**

   ```
   sha256sum ngeon.txt
   # Output: 1596dc5fabfc20ecf1aefcddb99ba09ce73e44564eeba36ee725c49b59aa4511  ngeon.txt
   ```

4. **แก้ไขไฟล์**

   ```
   echo ข้อความใหม่ > ngeon.txt
   ```

5. **แสดง content หลังแก้ไข**

   ```
   cat ngeon.txt
   # Output: ข้อความใหม่
   ```

6. **ตรวจสอบค่า Hash ของไฟล์หลังแก้ไข**

   ```
   sha256sum ngeon.txt
   # Output: 23e54cf06373adef12303920d8f7aba0a797761377fa61753c6f565ee13445b8  ngeon.txt
   ```

## ตารางเปรียบเทียบ

| สถานะ | เนื้อหาไฟล์ | SHA-256 |
|---|---|---|
| ก่อนแก้ไข | KUSRC | `1596dc5fabfc20ecf1aefcddb99ba09ce73e44564eeba36ee725c49b59aa4511` |
| หลังแก้ไข | ข้อความใหม่ | `23e54cf06373adef12303920d8f7aba0a797761377fa61753c6f565ee13445b8` |

## สรุปผลการทดลอง

หลังแก้ไขเนื้อหาไฟล์ ค่า SHA-256 เปลี่ยนไปจากเดิมทั้งหมด แสดงให้เห็นว่าการเปลี่ยนแปลงเพียงเล็กน้อยก็ทำให้ค่า Hash ต่างกัน จึงใช้ Hash ตรวจสอบได้ว่าไฟล์ถูกแก้ไขหรือเสียหายหรือไม่ (Integrity Checking)

## ภาพหลักฐานการทดลอง (Screenshot)

![Integrity Checking in Linux](/img/integrity-checking.png)
