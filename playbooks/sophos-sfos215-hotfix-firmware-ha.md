---
title: "Sophos SFOS 21.5: ลง hotfix / firmware บนคู่ HA + ตรวจว่า hotfix ลงครบ"
id: "sophos-sfos215-hotfix-firmware-ha"
versions: SFOS 21.5
vendor: Sophos
families: sophos_sfos
triggers: [sophos, sfos, xgs]
sources: ["https://docs.sophos.com/nsg/sophos-firewall/21.5/Help/en-us/webhelp/onlinehelp/HighAvailablityStartupGuide/HAManage/HAFirmwareUpgrade/index.html", "https://support.sophos.com/support/s/article/KBA-000010589", "https://docs.sophos.com/nsg/Sophos-firewall/21.5/Help/en-us/webhelp/onlinehelp/AdministratorHelp/BackupAndFirmware/Firmware/FirmwareFAQs/index.html", "https://docs.sophos.com/nsg/sophos-firewall/21.5/Help/en-us/webhelp/onlinehelp/HighAvailablityStartupGuide/HAConfiguration/HAQuickHAConfigureActivePassive/index.html"]
---

> **หมายเหตุ**: ไฟล์นี้เน้น "ลำดับการอัปเกรดบนคู่ HA + ตรวจ hotfix" — หากต้องการหัวข้ออื่นๆ เช่น "HA status / sync", "สำรองข้อมูล" ให้ดูหัวข้อใน `sophos-sfos-21` ข้อ 'HA (Active-Passive) สถานะ / สลับเครื่อง / sync' และ 'อัปเกรด firmware / สำรองข้อมูล'

# Sophos SFOS 21.5: ลง hotfix / firmware บนคู่ HA + ตรวจ hotfix

> **ระวัง**: การลง firmware ทำให้ device รีบูตและมีช่วงที่ traffic สลับเครื่อง — วางแผน maintenance window และตรวจสอบ HA status หลังลง firmware ทุกครั้ง

## ลำดับการอัปเกรดบนคู่ HA

คำค้น: อัพเกรด HA, upgrade firmware HA, primary auxiliary

ที่มา: https://docs.sophos.com/nsg/sophos-firewall/21.5/Help/en-us/webhelp/onlinehelp/HighAvailablityStartupGuide/HAManage/HAFirmwareUpgrade/index.html — `The primary device (device A) upgrades the auxiliary device (device B). After the auxiliary device (device B) is upgraded and restarts, it becomes the primary device.`

### คำสั่งตรวจ

คำสั่งตรวจ:
```
system ha show details
```

อ่านผล: ดูรายละเอียด HA ของคู่เครื่อง (เทียบกับหน้า GUI ก่อนและหลังอัปเกรด)

ที่มา: https://docs.sophos.com/nsg/sophos-firewall/21.5/Help/en-us/webhelp/onlinehelp/HighAvailablityStartupGuide/HAConfiguration/HAQuickHAConfigureActivePassive/index.html — `To see the HA details on the CLI, enter the following command: system ha show details`

เมื่ออัพเกรด HA device กระบวนการมีดังนี้ (เอกสาร SFOS 21.5):

1. เริ่มอัพเกรดจาก **primary device** เท่านั้น
2. Primary device (device A) อัพเกรด auxiliary device (device B)
3. Auxiliary device (device B) ที่อัพเกรดแล้วรีบูต และกลายเป็น primary device
4. Former primary (device A) อัพเกรดตัวเองและรีบูต
5. หากตั้งค่า **Preferred primary device** ไว้ failover จะเกิดขึ้น และ device A กลับมาเป็น primary

## ตรวจว่า hotfix ลงครบ

คำค้น: ตรวจ hotfix, verify hotfix, version-info

ที่มา: https://support.sophos.com/support/s/article/KBA-000010589 — `Run the command: system diagnostic show version-info` — `The hotfix is applied if you see HF071525.1 or a later value in the Hotfix tag field.`

### คำสั่งตรวจ

คำสั่งตรวจ:
```
system diagnostic show version-info
```

### ตรวจสอบ hotfix tag

ตาม KBA-000010589:

1. เข้าถึง **Device Console** ของ firewall
2. รันคำสั่ง `system diagnostic show version-info`
3. ดูค่าในช่อง **Hotfix tag**:

   - ค่าที่ต้องเห็น: **HF071525.1** หรือ tag ที่ออกหลังจากนั้น (ตาม KBA: "or a later value")
   - **หมายเหตุ**: ค่านี้คือเกณฑ์ของ KBA-000010589 สำหรับชุดช่องโหว่ที่ระบุเท่านั้น — สำหรับ advisory อื่น ให้ดูค่า hotfix tag ที่ advisory นั้นระบุ

> **หมายเหตุ**: ตาม advisory [sophos-sa-20250721-sfos-rce](https://www.sophos.com/en-us/security-advisories/sophos-sa-20250721-sfos-rce): SFOS 21.5 GA โดน CVE-2025-6704 / 7624 / 7382 และ Sophos ออก hotfix สำหรับ 21.5 GA (21.5.0.171) — ตรวจว่า hotfix ลงครบด้วย KBA-000010589 (CVE-2024-13974 / 13973 ไม่กระทบ 21.5)

## ช่องโหว่ kernel TCP CVE-2026-98432 กับ SFOS 21.5 (hotfix HF110626.1)

คำค้น: cve-2026-98432, hf110626.1, kernel tcp, ช่องโหว่ kernel, hotfix list, 21.5 mr1, 21.5 mr2, 21.5 ga, อัปเกรด sfos
อาการ: advisory sophos-sa-20261102-linux-kernel-tcp (Updated 2026 Dec 8) ต้องรู้ว่า SFOS 21.5 ได้ hotfix หรือไม่ (advisory ระบุ Workaround: No)
คำสั่งตรวจ:
```
system diagnostic show version-info
system hotfix list
```
อ่านผล:
- SFOS 21.5 MR1 และ 21.5 MR2 มี hotfix แล้ว: "and on December 02, 2026 for v21.5 MR1, v21.5 MR2 and v19.0 MR2."
- SFOS 21.5 GA ไม่อยู่ในรายการรุ่นที่ได้ hotfix ต้องอัปเกรดก่อน: "As the hotfix isn't yet available for all firewall versions, you must first upgrade to a version listed above."
- `system hotfix list` ต้องเห็น HF110626.1 สถานะ Installed ("Confirm that HF110626.1 appears in the list.") ใน HA คำสั่งนี้ใช้ได้เฉพาะเครื่อง primary
วิธีแก้:
- 21.5 MR1 / MR2: hotfix ดาวน์โหลดเองถ้าเปิดติดตั้ง hotfix อัตโนมัติ (ค่าเริ่มต้นคือเปิด) แล้ว restart firewall เพื่อติดตั้ง
- 21.5 GA: อัปเกรดเป็นรุ่นที่ได้ hotfix ก่อน ตามหัวข้อ "ลำดับการอัปเกรดบนคู่ HA" หลังอัปเกรด hotfix อาจใช้เวลาถึง 30 นาทีจึงพร้อม แล้ว restart อีกครั้งเพื่อติดตั้ง
- ถ้ายังไม่เปิดติดตั้ง hotfix อัตโนมัติ วางเองที่ Device Console (เมนู 4): `system hotfix enable`
- hotfix ผูกกับเวอร์ชันที่ลง: "A hotfix applies to the SFOS version it's installed on and isn't part of the firmware yet."
ระวัง: ต้อง restart firewall ("Restarting the firewall interrupts traffic, so schedule it during a maintenance window.") บนคู่ HA ให้ restart เครื่อง auxiliary ก่อน รอให้กลับมา แล้วค่อย primary
ที่มา: Sophos Advisory: Linux Kernel TCP Vulnerability (CVE-2026-98432) https://www.sophos.com/en-us/security-advisories/sophos-sa-20261102-linux-kernel-tcp และ Sophos Firewall: Hotfix for CVE-2026-98432 kernel vulnerability https://community.sophos.com/sophos-xg-firewall/b/blog/posts/sophos-firewall-hotfix-for-cve-2026-98432-kernel-vulnerability

## NemesIIS CVE-2026-142748 ป้องกัน IIS หลัง Sophos Firewall (hotfix WAF HF121526.1)

คำค้น: nemesiis, cve-2026-142748, hf121526.1, ช่องโหว่ iis, asp.net, web server protection, protection policy, common threat filter, 2313414, 67593, 67594, 67595
อาการ: มี IIS เผยแพร่ผ่าน Sophos Firewall ต้องรู้ว่า SFOS 21.5 ได้ hotfix ของ WAF หรือไม่ และต้องตั้งค่าอะไร (คำแนะนำ Sophos, Updated December 15, 2026)
คำสั่งตรวจ:
```
system hotfix show
system hotfix list
```
อ่านผล:
- รายการรุ่นที่ได้ HF121526.1 มีเฉพาะ v23 (23.0 GA, 23.0 EAP1) และ v22 (22.0 MR3, 22.0 MR2, 22.0 MR1, 22.0 GA) ไม่มี SFOS 21.5 ในรายการ และหน้านั้นไม่ได้อธิบายกรณี 21.5
- `system hotfix show` ปกติขึ้น "Hotfix auto installation is Enabled"
- บน v22 / v23 ดู `system hotfix list` ว่ามี HF121526.1 หรือยัง (hotfix นี้ "No appliance reboot is required.")
- "Standard DNAT / port-forwarding rules bypass WAF inspection." = IIS ที่เปิดด้วย DNAT ไม่ได้การป้องกันจาก hotfix นี้
วิธีแก้:
- IPS: ผูก IPS policy กับทุก rule ที่เปิด inbound ไป IIS ตั้งเป็น Drop ไม่ใช่ alert only ใช้ signature ล่าสุด "including signature IDs 2313414, 67593, 67594, 67595"
- WAF: ไปที่ Web Server Protection > Protection Policies แก้ policy ของ IIS ที่เผยแพร่ ตั้ง Mode เป็น Reject, เปิด Common threat filter, เลือก Application attacks แล้วตรวจว่า policy ผูกกับ rule ใน Web Server Protection > Web Server Rules และ rule นั้นทำ SSL/TLS offloading
- ลง .NET Framework cumulative update ของ Microsoft บน Windows ทุกเครื่องหลัง firewall (hotfix เป็นแค่ "perimeter-level virtual patching")
ระวัง: Mode Reject และ IPS แบบ Drop จะบล็อก traffic จริง อาจกระทบผู้ใช้ถ้าจับผิด ให้ทำในช่วง maintenance และเฝ้าดู log (ผลกระทบนี้ไม่พบที่มาในหน้า Sophos)
ที่มา: Sophos NemesIIS (CVE-2026-142748) Sophos Firewall guidance https://www.sophos.com/en-us/blog/nemesiis-cve-2026-142748-sophos-firewall-guidance
