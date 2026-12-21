---
id: fortigate-74-psirt-sslvpn-web-mode
title: FortiGate 7.4 PSIRT: SSL VPN web mode (FG-IR-26-287)
families: fortinet_fortios
triggers: fg-ir-26-287, cve-2026-142391, fortigate ssl vpn web mode, fortigate sslvpn portal, fg-vd-10009644, fortigate psirt sslvpn
vendor: Fortinet
versions: FortiOS 7.4.x
sources: https://www.fortiguard.com/psirt/FG-IR-26-287
---

# FortiGate 7.4 PSIRT: SSL VPN web mode (FG-IR-26-287)

## FG-IR-26-287 ขโมย session ผ่าน SSL VPN web mode (FortiOS 7.4 ทุกรุ่น)

คำค้น: fg-ir-26-287, cve-2026-142391, ssl vpn web mode, sslvpn portal, session hijacking, ขโมย session, ช่องโหว่ ssl vpn, ช่องโหว่ sslvpn, agentless vpn, fg-vd-10009644, virtual patch, psirt ธันวาคม
อาการ: FortiGuard ประกาศ "Session Hijacking via Global Scope Override in SSLVPN Portal JavaScript" (CVE-2026-142391, Published Dec 9, 2026) ระดับ Medium CVSSv3 4.9 ต้องรู้ว่า FortiOS 7.4 อยู่ในข่ายหรือไม่
คำสั่งตรวจ:
```
get system status
```
อ่านผล:
- FortiOS 7.4: "7.4 all versions" ทางแก้ "Migrate to a fixed release" = อัปเกรดภายในสาย 7.4 (รวม 7.4.13 และ 7.4.14) ไม่ปิดช่องโหว่นี้
- FortiOS 7.6: "7.6.0 through 7.6.7" ทางแก้ "Upgrade to 7.6.8 or above" / FortiOS 8.0: "8.0.0" ทางแก้ "Upgrade to 8.0.1 or above"
- ช่องโหว่อยู่ใน web mode ของ SSL VPN ผู้โจมตีไม่ต้องยืนยันตัวตน แต่เหยื่อต้องเปิดเว็บเซิร์ฟเวอร์ของผู้โจมตี
- Known Exploited: No
วิธีแก้:
- ปิด web mode ถ้าไม่ได้ใช้: "Disable SSL VPN web mode (agentless VPN from 7.6.3 onwards) if it is not actively used." (หน้า advisory ไม่ได้ให้คำสั่ง CLI)
- หรือใช้ virtual patch: "FG-VD-10009644.0day." มีใน FMWP db update 26.082
- แก้ถาวร: ย้ายไปสายที่แก้แล้วตาม Upgrade Path ของ Fortinet และตรวจ advisory อื่นของรุ่นปลายทางก่อนเลือกรุ่น
ระวัง: ผู้ใช้ที่เข้า SSL VPN ผ่านเบราว์เซอร์จะใช้ไม่ได้เมื่อปิด web mode (ไม่พบที่มาของผลกระทบในหน้า advisory ให้ตรวจก่อนว่ามีผู้ใช้หรือไม่) / การอัปเกรดหรือข้ามสายเวอร์ชันทำให้เครื่อง reboot ต้องทำในช่วง maintenance และวางแผนคู่ HA
ที่มา: FortiGuard PSIRT FG-IR-26-287 https://www.fortiguard.com/psirt/FG-IR-26-287
