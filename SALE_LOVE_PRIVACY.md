# นโยบายความเป็นส่วนตัวของ SaleLove / SaleLove Privacy Policy

**วันที่มีผลบังคับใช้ / Effective date:** 23 ธันวาคม 2026  
**แอป / App:** SaleLove (Bundle ID: `com.salelove.app`)  
**ติดต่อ / Contact:** panuvat.mail@icloud.com

---

## ภาษาไทย

### 1. ภาพรวม
SaleLove (“แอป”) เป็นเครื่องมือสำหรับเซลล์ขายรถ ใช้คิดค่างวด เปรียบเทียบทางเลือก จัดการแคตตาล็อก และออกใบเสนอราคา โดยออกแบบให้ทำงานแบบ **local-first / ออฟไลน์ 100%** แอปไม่มีบัญชีผู้ใช้ ไม่ต้องล็อกอิน ไม่มีเซิร์ฟเวอร์หลังบ้าน ไม่มีการวิเคราะห์การใช้งาน (analytics) ไม่มีโฆษณา และไม่มี SDK ของบุคคลที่สาม

### 2. ข้อมูลที่แอปเก็บและประมวลผล
แอปเก็บข้อมูลต่อไปนี้ **ไว้ในอุปกรณ์ของคุณเท่านั้น** และไม่ส่งออกไปยังเซิร์ฟเวอร์ของผู้พัฒนา:
- ข้อมูลที่คุณกรอกเอง เช่น ราคารถ ส่วนลด เงินดาวน์ เงื่อนไขไฟแนนซ์ แคมเปญ ของแถม และข้อมูลใบเสนอราคา (รวมถึงชื่อ/ข้อมูลลูกค้าที่คุณพิมพ์หรือบันทึกในเอกสาร)
- ข้อมูลแคตตาล็อก เช่น รุ่นรถ รุ่นย่อย สี สเปก และรูปภาพที่คุณเลือกจากคลังภาพ
- ข้อมูลโปรไฟล์ผู้ขาย เช่น ชื่อโชว์รูม ชื่อเซลล์ เบอร์โทร และโลโก้
- การตั้งค่าแอปและประวัติใบเสนอราคา/เวอร์ชัน

ข้อมูลเหล่านี้ถูกเก็บในฐานข้อมูล SwiftData และพื้นที่เอกสารของแอปบนอุปกรณ์ (Documents/Media สำหรับรูปภาพ และ UserDefaults สำหรับการตั้งค่า)

### 3. การเข้าถึงคลังภาพ
แอปใช้ตัวเลือกภาพของระบบ (PhotosPicker) เพื่อให้คุณเลือกรูปสำหรับแคตตาล็อกหรือโลโก้ แอปไม่ขอสิทธิ์เข้าถึงคลังภาพทั้งหมด และไม่ได้อ่านรูปอื่นนอกรูปที่คุณเลือก

### 4. การแชร์และการสำรองข้อมูล
- การแชร์รูปภาพ PDF หรือข้อความใบเสนอราคาเกิดขึ้นก็ต่อเมื่อคุณสั่งแชร์ผ่าน Share Sheet ของระบบเท่านั้น ปลายทางที่คุณเลือก (เช่น LINE ไฟล์ หรือแอปอื่น) อยู่ภายใต้นโยบายของบริการนั้น
- ไฟล์สำรอง `.salelove` ถูกบันทึกหรือส่งออกไปยังตำแหน่งที่คุณเลือกเอง (เช่น Files) แอปไม่สำรองข้อมูลขึ้นคลาวด์อัตโนมัติ
- หากคุณตั้งรหัสผ่านสำหรับไฟล์สำรอง แอปจะเข้ารหัสไฟล์ด้วย AES-GCM และสร้างคีย์ด้วย PBKDF2-HMAC-SHA256 ภายในอุปกรณ์ของคุณเท่านั้น ผู้พัฒนาไม่สามารถเข้าถึงหรือกู้คืนรหัสผ่านได้

### 5. การเก็บรวบรวมและการแบ่งปันข้อมูล
- **ไม่มีการเก็บข้อมูลออกจากอุปกรณ์** ไม่มีการส่งข้อมูลไปยังผู้พัฒนา บริการวิเคราะห์ เครือข่ายโฆษณา หรือบุคคลที่สาม
- **ไม่มีการติดตาม (Tracking)** และไม่มีการใช้ Advertising Identifier (IDFA)
- ไม่มีการขายหรือเปิดเผยข้อมูลส่วนบุคคลให้บุคคลที่สาม

### 6. การเก็บรักษาและการลบข้อมูล
ข้อมูลอยู่ในอุปกรณ์ของคุณจนกว่าคุณจะลบเอง คุณสามารถลบข้อมูลได้จากภายในแอป (เช่น ล้างดีล ล้างรายการเปรียบเทียบ ลบใบเสนอราคา ลบรุ่น/รูป หรือล้างข้อมูลทั้งหมดในหน้าตั้งค่า) หรือลบแอปออกจากอุปกรณ์ ไฟล์สำรองหรือเอกสารที่คุณส่งออก/แชร์ไปแล้วจะอยู่นอกการควบคุมของแอปและต้องลบจากตำแหน่งนั้นเอง

### 7. ความปลอดภัย
แอปใช้กลไกป้องกันข้อมูลของระบบปฏิบัติการ (sandbox และ data protection ของ iOS) และรองรับการเข้ารหัสไฟล์สำรองด้วยรหัสผ่านตามที่กล่าวข้างต้น อย่างไรก็ตาม โปรดเก็บรักษาอุปกรณ์และรหัสผ่านสำรองของคุณให้ปลอดภัย

### 8. เด็ก
แอปไม่ได้มุ่งเป้าไปที่เด็กอายุต่ำกว่า 13 ปี และไม่เก็บข้อมูลส่วนบุคคลจากเด็กโดยเจตนา

### 9. การเปลี่ยนแปลงนโยบาย
หากมีการเปลี่ยนแปลงนโยบายนี้ ผู้พัฒนาจะอัปเดตเอกสารนี้และระบุวันที่มีผลบังคับใช้ใหม่

### 10. ติดต่อ
หากมีคำถามเกี่ยวกับความเป็นส่วนตัว กรุณาติดต่อ: **panuvat.mail@icloud.com**

---

## English

### 1. Overview
SaleLove (the “App”) is a local-first, offline tool for car sales professionals to calculate installments, compare options, manage a vehicle catalog, and create quotations. The App has no user accounts, no login, no backend server, no analytics, no advertising, and no third-party SDKs.

### 2. Data the App Stores and Processes
The App stores the following data **only on your device** and does not transmit it to the developer’s servers:
- Information you enter, such as vehicle prices, discounts, down payments, financing terms, campaigns, gifts, and quotation details (including customer information you type into a quotation)
- Catalog data such as car models, variants, colors, specifications, and photos you select from your photo library
- Seller profile information such as showroom name, seller name, phone number, and logo
- App settings and quotation history/versions

This data is stored in the App’s on-device SwiftData database and app container (Documents/Media for images and UserDefaults for settings).

### 3. Photo Library Access
The App uses the system PhotosPicker so you can choose photos for the catalog or logo. The App does not request full photo library access and does not read photos other than those you select.

### 4. Sharing and Backups
- Images, PDFs, or quotation text are shared only when you choose to share them through the system Share Sheet. The destination you select (e.g., LINE, Files, or another app) is governed by that service’s own policies.
- `.salelove` backup files are saved or exported only to locations you choose (e.g., Files). The App does not automatically back up data to the cloud.
- If you set a password for a backup, the App encrypts the file with AES-GCM and derives the key with PBKDF2-HMAC-SHA256 entirely on your device. The developer cannot access or recover your password.

### 5. Data Collection and Sharing
- **No data is collected off-device.** No data is sent to the developer, analytics providers, advertising networks, or other third parties.
- **No tracking** and no use of the Advertising Identifier (IDFA).
- We do not sell or disclose personal data to third parties.

### 6. Retention and Deletion
Data remains on your device until you delete it. You can delete data inside the App (e.g., clear a deal, clear comparisons, delete quotations, delete models/photos, or clear all data in Settings) or by uninstalling the App. Backup files or documents you have exported or shared are outside the App’s control and must be deleted separately.

### 7. Security
The App relies on iOS sandboxing and data protection, and supports optional password-encrypted backup files as described above. Please keep your device and backup passwords secure.

### 8. Children
The App is not directed to children under 13 and does not knowingly collect personal information from children.

### 9. Changes to This Policy
If this policy changes, the developer will update this document and its effective date.

### 10. Contact
For privacy questions, please contact: **panuvat.mail@icloud.com**
