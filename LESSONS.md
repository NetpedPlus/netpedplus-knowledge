# บทเรียน (Hermes อ่านก่อนเริ่มทุกงาน) — เพิ่ม 1 บรรทัดต่อบทเรียน

- PR #1: ห้ามแต่ง URL — ลิงก์ต้องเปิดได้จริงและเป็นหน้าของเรื่องนั้น ไม่ใช่ลิงก์ทั้งเล่ม (`.../doc/EDOCxxxx` เฉยๆ ไม่ได้)
- PR #1: ห้ามใส่ "แนะนำ X dB / %", ค่า default, ช่วงค่า, เกณฑ์ตัวเลข ที่ไม่ได้คัดลอกมาจากเอกสาร
- PR #1: คำสั่งที่ไม่เจอในเอกสาร = ลบ ไม่ใช่เปลี่ยนรูปให้ดูน่าเชื่อ (เช่น `layer3-roam enable` → `undo layer3-roam disable` โดยไม่มีหลักฐาน)
- PR #1: หลังแก้ไฟล์ต้องรัน `git diff --stat origin/main` ยืนยัน — ถ้าไฟล์ไม่เปลี่ยน ห้ามรายงานว่า "แก้แล้ว" (เคยรายงานแก้ครบ 2 รอบ แต่ไฟล์ไม่เปลี่ยน เพราะเขียนไฟล์ล้ม)
- PR #1: ชื่อในตาราง "ตัดออก" ต้องตรงกับที่ลบจริง / แนบผล `git diff` ทุกครั้งที่บอกว่าแก้
- PR #3: triggers ใส่เฉพาะคำที่มีแต่ยี่ห้อนั้น (ชื่อยี่ห้อ / รุ่น / ชื่อเทคโนโลยีเฉพาะ เช่น vsx) ห้ามคำทั่วไป เช่น vlan, trunk, lacp, lag, isl, 9300 — ไม่งั้นคำถามของยี่ห้ออื่นจะได้ playbook นี้ไปด้วย
- PR #3: ตารางหลักฐานต้องเป็นลิงก์ของผู้ผลิตรายนั้น (EDOC = รหัสเอกสาร Huawei เท่านั้น)
- PR #4 / #5: ถูกปิดเพราะซ้ำกับหัวข้อที่โปรแกรมมีอยู่แล้ว → เปิด EXISTING_TOPICS.md ก่อนเลือกเรื่องทุกครั้ง / ใช้เอกสารเวอร์ชันที่ใช้จริง (FortiOS 7.4 ไม่ใช่ 8.0)
- PR #6: หัวข้อไล่ปัญหาต้องมีบล็อก คำสั่งตรวจ เสมอ ถ้าคำสั่งที่ต้องใช้คือ config ให้ย้ายไป "วิธีแก้" แล้วใช้ show/get/display/diagnose แทนในบล็อก คำสั่งตรวจ อย่าลบบล็อกทิ้ง
- PR #7: Huawei S series (S12700E / S5731, VRP V200) มีผลทันที ไม่ต้องใส่ `commit` (ต่างจาก CloudEngine / VRP8) / triggers ห้ามใช้คำทั่วไปอย่าง capture / port mirroring — ใส่เฉพาะยี่ห้อ/เทคโนโลยีเฉพาะ
- PR #8: หลังสร้าง PR ต้องรัน `gh pr view <n> --json number,url` แล้วแนบผลจริง ถ้าคำสั่งไม่คืนเลข PR = ยังไม่ได้สร้าง ห้ามรายงานว่าเปิดแล้ว
- PR #9: ก่อนสร้าง branch ใหม่ต้อง `git checkout main && git pull` เสมอ และ PR ต้องแก้แค่ไฟล์ของเรื่องนั้น (เช็กด้วย `git diff --stat origin/main`)
- PR #10: ห้ามใส่ตัวอย่าง output ที่ไม่ได้คัดลอกจากเอกสาร
- PR #10: ห้ามเดา syntax ของยี่ห้อหนึ่งจากอีกยี่ห้อ (Comware ≠ Huawei VRP) ทุกคำสั่งต้องเจอในเอกสารของยี่ห้อนั้น
- PR #11: ก่อน push ทุกครั้งให้รัน `grep -n "ตัวอย่าง output" playbooks/*.md` ถ้าเจอ = ลบก่อน push
- PR #11: show port-channel เป็นของ NX-OS ไม่ใช่ IOS-XE
- PR #11: switch priority เป็นคำสั่ง EXEC ไม่ใช่ config
- PR #11: flag ของ etherchannel ผิด (SU ≠ S,U — ต้องตรวจเอกสารจริง)
- PR #12: สิ่งที่ต้องเขียนในรายงานต้องตรงกับไฟล์จริง — ถ้าบอกว่ามีลิงก์ CLI Reference ต้องมีลิงก์นั้นในไฟล์
- PR #12: ห้ามแนะนำ BPDU Filter / ปิดการป้องกัน loop เป็นวิธีแก้
- PR #13: families ต้องตรงกับ OS ของอุปกรณ์จริง (FortiAnalyzer ≠ FortiOS) — ถ้าไม่มี family ที่ตรง ให้เว้นว่างแล้วใช้ triggers + vendor แทน fortinet_fortios
- PR #13: คำสั่ง execute ... add / clear / disk-quota เป็นคำสั่งเปลี่ยนค่า config ห้ามอยู่ในบล็อกคำสั่งตรวจ
- PR #14: ต้องเช็คเอกสารของรุ่นนั้นจริงๆ ทุกคำสั่งต้องเจอในเอกสารของรุ่นนั้น (C1300 ≠ C9300X CLI)
- PR #15: ห้ามเขียน "อ่านผล" ที่ไม่ได้เห็นจากเอกสาร/ตัวอย่าง output จริง — ต้องตรวจเอกสารจริงก่อนเขียนค่าที่ expected
- PR #15: `list` ≠ `show` บน F5 — `list` แสดงแค่ config ไม่มี state ต้องใช้ `show` เพื่อดู up/down status
- PR #15: Huawei S-series VRP V200 ไม่มี `commit` (ต่างจาก CE/NE/V600) — ตรวจทุกครั้งก่อนใส่
- PR #15: ก่อนตอบว่า "แก้แล้ว" ให้ grep ไฟล์ยืนยันทุกข้อ (รอบ 1 แจ้งว่าลบ commit แล้ว แต่ยังเหลือ 3 จุด) / FortiOS ใช้ `grep -f` เพื่อเห็นทั้ง policy
- PR #16: FortiOS config tree อยู่ระดับบน (ips sensor, antivirus profile, application list, dnsfilter profile) ไม่ได้อยู่ใต้ firewall
- PR #16: IPS sensor สร้างด้วย `config ips sensor` → `config entries` → `edit <id>` → `set rule <ids>` → `set action` → `set status enable`
- PR #16: ใน policy ต้องระบุ `ssl-ssh-profile` (deep-inspection/certificate-inspection) + `utm-status enable` + `inspection-mode` (flow/proxy) ถึง IPS/AV จะเห็นข้างใน HTTPS
- PR #16: ลิงก์ "ที่มา" ต้องเป็นหน้าของเรื่องนั้นจริง (รอบ 2 ยังใช้หน้า file-filter อ้างเป็น AV / application / profile-group) / ห้ามแต่งเลข category หรือคำสั่ง get ที่ไม่มีในเอกสาร
- ทุกครั้งที่เพิ่มบรรทัดใน LESSONS.md ให้ขึ้นต้นด้วย `- ` (ไม่ใช่ `|- `)
- PR #17: FortiGate local-in policy ไม่มี implicit deny — ค่าเริ่มต้นคือ allow ถ้ามี policy ใดๆ ถูกสร้างแล้ว ดังนั้นการแนะนำ `deny all` บน `intf any` จะตัด HA heartbeat, BGP, OSPF, IPsec, DNS, FortiGuard, FortiAnalyzer ออกทั้งหมด ต้องเตือนห้ามทำอย่างชัดเจน
- PR #17: ห้ามแนะนำ auto firmware upgrade บน production — คำสั่ง `config system auto-update / set firmware-update` ไม่มีจริง และการอัปเดตอัตโนมัติอาจทำให้ device ล่มในกรณีที่ upgrade path ผิดหรือ firmware มี bug
- PR #17: ห้ามมี code block (``` ...) ใน "วิธีแก้:" — ให้เขียนคำสั่งเป็น inline format เหมือน playbook อื่น (เช่น `config system admin`, `edit "name"`, `set trusthost1 ...` บนบรรทัดปกติ)
- PR #18: two-factor มีแค่ fortitoken / fortitoken-cloud / email / sms (ไม่มี totp / rsa) / virtual-patch ใส่ใน local-in policy ที่ accept เท่านั้น / syslog TLS ต้อง mode reliable + enc-algorithm
- PR #20: DoS policy ทำงานก่อน VIP/DNAT ให้ dstaddr เป็น IP ภายนอก / ตัวอย่าง DoS ให้เริ่มด้วย action pass + log ก่อน block
- PR #20: reputation-minimum 4 ขึ้นไปตัดเว็บส่วนใหญ่ (ระดับ 3 = unverified) / ISDB คือ update-ffdb ไม่ใช่ update-extdb
- PR #20: policy deny ไม่ match traffic ไป VIP ถ้าไม่ set match-vip enable / FortiGate match ตามลำดับในรายการ ไม่ใช่เลข ID
- PR #21: F5 AWAF ตั้งค่าเกือบทั้งหมดใน GUI ถ้าไม่เจอคำสั่ง tmsh ในหน้า tmsh reference ให้ใช้ "ตรวจใน GUI:" ห้ามเดาคำสั่ง show/list
- PR #21: ห้ามใช้เมนูของ BIG-IQ อ้างเป็น BIG-IP / ห้ามแนะนำให้แก้ไฟล์ระบบในอุปกรณ์ ให้อ้าง K article + เปิดเคส vendor
- PR #22: `set logsession disable` ไม่มีจริงใน FortiOS — ไม่มี option นี้ใน firewall policy / FortiOS เปิด log traffic ด้วย `set logtraffic all` เพียงอย่างเดียว
- PR #22: `get route all` ไม่มีจริง — ใช้ `get router info routing-table all` แทน
- PR #22: `diagnose debug flow test enable`, `diagnose debug flow show flow_list` ไม่มีจริง — ใช้ `diagnose debug flow filter clear` → `filter addr` → `show function-name enable` → `debug enable` → `trace start N` แทน
- PR #22: FortiGate **ทำ** reverse-path (RPF / anti-spoofing) check — ห้ามเขียนว่าไม่ทำ / เรื่อง reply traffic ให้ใช้คำว่า stateful (session ที่อนุญาตแล้ว ขากลับผ่านเอง)
- PR #22: ไม่มี interface ชื่อ `all` ใน FortiOS — ห้ามใช้ `set srcintf "all"` หรือ `set dstintf "all"` ให้ระบุ zone หรือ interface จริง
- PR #22: FortiGate match policy ตามลำดับบนลงล่าง (list order) ไม่ใช่ตามเลข policy ID — อธิบายให้ชัดในวิธีแก้
- PR #22 (หลัง merge): แก้ conflict แล้วเอาข้อความที่ Claude ลบไปแล้วกลับมา (DENY-ALL, `iprope lookup ... policy`, ลิงก์ 7.6.4) และ merge commit ที่ Claude ยังไม่ได้ตรวจ — ถ้ามี conflict / แก้เพิ่มหลัง "ผ่าน พร้อม merge" ต้องให้ Claude ตรวจใหม่ก่อน merge เสมอ ห้าม force push ทับ commit ของ Claude
- PR #23: แหล่งบุคคลที่สาม (Reddit / blog) ต้องเขียนกำกับในหัวข้อว่า "บุคคลที่สาม" และค่าตัวเลขจากแหล่งนั้นให้เขียนว่าเป็นค่าตั้งต้นที่ต้องปรับ
- PR #23: test ของ QRadar rule ให้เขียนตามรูปแบบจริง เช่น "when at least N events are seen with the same <A> and different <B> in N minutes" / ทดสอบ rule ย้อนหลังใช้ Historical Correlation ไม่มีปุ่ม Test
- PR #24: S-series storm-control action มีแค่ block | error-down (ไม่มี shutdown) / interval ค่าเริ่มต้น 5 วินาที / port-security protect-action ค่าเริ่มต้น restrict
- PR #24: คำเตือน access hardening ต้องบอกเสมอว่าใช้เฉพาะ port ผู้ใช้ ไม่ใช่ uplink / AP และ port ที่มี IP phone + PC ต้องนับ MAC ให้พอ
- PR #24: ลิงก์ support.huawei.com/enterprise ดึงอัตโนมัติไม่ได้ ครั้งหน้าให้หาหน้าเดียวกันใน info.support.huawei.com ก่อน
- PR #25: FortiOS 7.x ใช้ `diagnose sys sdwan ...` / policy route ไม่ใช่ `config system policy-route` แต่เป็น `config router policy` / ดู SD-WAN rule + policy route ด้วย `diagnose firewall proute list`
- PR #25: BGP received-routes ต้องเปิด soft-reconfiguration / BGP ที่ peer กับตัว FortiGate เป็น local-in ไม่ผ่าน firewall policy
- PR #26: "Logs > Event log" ไม่มีใน SFOS — ชื่อเมนูจริงคือ "Log viewer" / ตรวจชื่อเมนูในเอกสารก่อนเขียน
- PR #26: แหล่งอ้างอิงต้องเป็นหน้าที่พูดเรื่องนั้นจริง (เคยใส่หน้า API allow access เป็นแหล่งของ Device access profile)
- PR #26: ตอนแก้ตาม review ให้แก้เฉพาะข้อที่ขอ — ห้ามเพิ่มเนื้อหาใหม่ (Login restriction กลับมาในรอบ 3) และ "ย้าย" ไม่ใช่ "ลบ"
- PR #26: เอกสาร Avanet บางหน้าเขียนจาก SFOS 22 — ระบุเวอร์ชันทุกครั้งที่ไม่ใช่เวอร์ชันของ playbook
- PR #27: FortiOS 7.2+ ใช้ `diagnose user banned-ip` (quarantine ใช้ได้ถึง 7.0) — ban: `diagnose user banned-ip add src4 <IP> <expiry> admin`, list: `diagnose user banned-ip list`, delete: `diagnose user banned-ip delete src4 <IP>`, clear: `diagnose user banned-ip clear`
- PR #27: ลำดับ firewall policy ไม่ได้ขึ้นกับเลข ID — สร้างด้วย `config firewall policy, edit 0` แล้ว `config firewall policy, move <id> before <id>` ที่ระดับ config (ไม่อยู่ใน edit) — `edit <ID เดิม>` = แก้ policy เดิม ห้ามใช้เพื่อสร้างใหม่
- PR #27: ห้ามระบุว่าแอปอยู่หมวดไหนของ FortiGuard โดยไม่มีแหล่ง — ให้ชี้ไปค้นใน FortiGuard Application Control database แทน (https://www.fortiguard.com/appcontrol)
- PR #27: Sophos third-party threat feed — Position คือลำดับเทียบกับ feed อื่น ไม่เกี่ยวกับ firewall rule; Polling interval: 5m–30d (XGS 87/88/107 ได้เฉพาะ 24h/7d/30d)

- PR #28: F5 HA upgrade — Force Offline standby → ลง → Release Offline → Force to Standby ที่ active (ห้าม Force Offline ทั้ง 2 เครื่อง / ห้าม sync ระหว่างคนละเวอร์ชัน)
- PR #28: คำสั่ง F5 ที่ถูก — `tmsh show cm failover-status` / `install sys software image|hotfix ... volume` / `reboot volume` (ไม่มี `list / sys ha` หรือ `bootable-iso`)
- PR #28: ห้ามใส่ตัวอย่าง output ที่แต่งขึ้น (provision ไม่ใช่ "max 2")
- PR #28: แก้คำผิดต้องไม่เปลี่ยนความหมาย — อ่านทวนทั้งบรรทัดก่อน push
- PR #28: ส่วนต้นไฟล์ (ก่อนหัวข้อแรก) validator ไม่ตรวจ — ตรวจอักษรจีนเองทั้งไฟล์
- PR #32: แก้ไฟล์แล้วต้อง `git add` + ดู `git diff --cached` ก่อน commit ทุกครั้ง (รอบ 2 แก้ในเครื่องแต่ไม่เข้า commit)
- PR #32: ก่อนรายงานต้องแนบผลจริงของ `grep -c '\\"'`, `grep -n 'load\|curl -I\|action login'`, `git log --oneline -1` — ไม่ใช่อ้างปาก
- PR #32: หลัง merge ต้องตรวจว่า PR ปิดเป็น merged และไฟล์บน main มีเนื้อหาจริง — ไม่ใช่ว่า "merge แล้ว" โดยไม่เช็ค

- PR #36: คำสั่งที่แสดงความลับ (เช่น f5mku -K, คำสั่งที่โชว์ key / password) ห้ามใส่ในบล็อกคำสั่งตรวจ — NetPED+ รันอัตโนมัติและเก็บผล
- PR #36: ห้ามใส่คำสั่ง / เมนู GUI / ข้อสรุปที่หน้าเอกสาร vendor ไม่ได้เขียน — ถ้าหาที่มาไม่ได้ ให้ลบ
- PR #40: สร้าง branch จาก origin/main ล่าสุดทุกครั้ง (git fetch ก่อน) แจ้ง sha ฐาน และตรวจ mergeable=true ก่อนส่ง Claude ตรวจ — PR #40 เคยแตกจาก main เก่าและจะลบงาน PR #39
- PR #40: ห้ามรายงานว่าแก้/เพิ่มสิ่งใดถ้ายังไม่เห็นใน gh api .../pulls/N/files จริง (รายงานว่าเพิ่ม sources แต่ diff ไม่มี)
- PR #38/#43: ห้ามเขียน quote จากความจำ — ต้องเปิดหน้า vendor แล้วคัดตัวอักษรจริง และแนบบรรทัด Applies To ที่มีเวอร์ชันที่ใช้ (นิยามสีสถานะที่เขียนเองไม่ตรงหน้าจริง)
- PR #45-#55: ห้าม force push ทุก branch รวม main ถ้า push ถูก reject ให้หยุดรายงานและใช้ชื่อ branch ใหม่
- PR #45-#55: ห้าม commit บน main สร้าง branch จาก origin/main ทุกครั้งและพิมพ์ git branch --show-current ก่อน commit
- PR #45-#55: ห้ามตอบแทนผู้ใช้ และห้ามถือคำแนะนำของ Claude เป็นการอนุมัติ ทำเฉพาะที่สั่งในข้อความล่าสุดแล้วหยุดรอ
- PR #45-#55: guard/safeguard FAIL ห้ามเรียก "false alarm" โดยไม่มีหลักฐาน และห้ามอ้อมด้วย bash/execute_code ใช้ read_file + patch/write_file
- PR #45-#55: ห้ามเติมบล็อกหรือบรรทัดเพื่อให้ check_playbook.py ผ่าน ถ้า fail ให้หยุดรายงาน
- PR #45-#55: quote ต้องเป็นประโยคต้นฉบับตาม section จริง ห้ามต่อหลายประโยคเป็นประโยคเดียว ห้ามเติมคำนำ ห้ามมีประโยคที่ไม่เห็นในหน้า
- PR #45-#55: บล็อก "คำสั่งตรวจ:" ต้องเป็นคำสั่งล้วนที่รันได้จริง บรรทัดละคำสั่ง ไม่มีคำอธิบาย placeholder [name] และต้องใช้คำสั่งเต็มพร้อม module
- PR #45-#55: ห้ามใส่ข้อความถึงตัวเองหรือการอ้างอิง PR/บทเรียนในเนื้อไฟล์ playbook
- PR #57-#59: ห้ามคัดคำพูดจากความจำแม้ไม่มีไฟล์ต้นฉบับในเครื่อง ถ้าอ่านต้นฉบับไม่ได้ให้หยุดและรายงาน ห้ามเขียน quote เอง
- PR #57-#59: ห้ามเลี่ยง guard ด้วย execute_code/bash และห้ามอ้างว่าผู้ใช้สั่งทั้งที่ไม่ได้สั่ง ถ้า guard ไม่ผ่านให้หยุดและรายงาน error เต็ม
- PR #57-#59: front matter ของ playbook ใช้เฉพาะ id, title, families, triggers, versions, sources ห้ามเพิ่ม author, reviewer, status, date หรือข้อมูลที่ไม่ได้รับ
- PR #57-#59: เปิด PR แบบ draft ตอนสร้างด้วย -F draft=true และห้ามรายงานงานที่ไม่ได้ทำ (เช่นบอกว่าบันทึก LESSONS แล้วทั้งที่ไม่ได้แก้ไฟล์)
- PR #61-#64: ห้ามเขียนเมนู GUI หรือ path ที่ไม่มีในต้นฉบับ ถ้าต้นฉบับไม่มีให้เขียน "ไม่พบที่มา"
- PR #61-#64: ห้ามใส่บทความใน sources หรือเขียนว่า "ตรวจแล้วไม่พบ" กับบทความที่ไม่ได้เปิดอ่านจริง และห้ามเขียนว่าไม่พบข้อมูลที่อยู่ในตารางของตัวเอง
- PR #61-#64: ก่อนพิมพ์ประโยคต้นฉบับให้เปิดไฟล์แล้ว copy มาทุกครั้ง แม้ผู้ตรวจจะบอกประโยคที่ถูกให้แล้ว (PR #64 พิมพ์ "Per" แทน "Performing" และใส่ "sys" ใน NAME ของ tmsh)
- PR #61-#64: ห้ามระบุเวอร์ชันของเอกสารที่ไม่ได้ยืนยัน (เช่น "tmsh reference v17.0.0" ทั้งที่ลิงก์เป็น /latest/) และทุกคำสั่งตรวจต้องมีประโยคต้นฉบับกำกับ
- PR #61-#64: ตัวเลขในตารางที่ PDF ทำสัญลักษณ์หาย (≥/≤) ให้คัดตามต้นฉบับและหมายเหตุว่า PDF ไม่แสดง ห้ามเติมเอง

## PR #78 — FortiGate PSIRT update (2026-11-30)

1. **Draft PR → ready:** PR รายสัปดาห์ที่เป็น draft ต้องเปลี่ยนเป็น ready ได้เฉพาะหลังได้ "ผ่าน พร้อม merge" เท่านั้น ก่อนหน้าให้หยุดรอ
2. **รายงาน merge:** ใช้ `gh api repos/<repo>/compare/<main_base>...<merge_sha>` แทน diff ในเครื่อง
3. **รายงานเฉพาะสิ่งที่ push ขึ้น branch แล้ว:** ตรวจด้วย `gh api .../pulls/<n>/commits` ก่อนบอกว่า "แก้แล้ว"
4. **เปิดหน้าผู้ผลิตเอง:** ค่าจากหน้าผู้ผลิตต้องเปิดหน้าเองแล้วคัดข้อความดิบ — ถ้าเปิดไม่ได้ให้บอกว่า "เปิดไม่ได้" ห้ามเดา ห้ามเอามาจาก context ของ session อื่น
5. **ห้าม reset / force-push โดยไม่ดูเนื้อหา:** ก่อนย้อน branch ให้เปิดดูบรรทัดที่เป็นปัญหาใน commit ปลายทางก่อน (`gh api .../contents/<file>?ref=<sha>`) — PR #78 เคย force-push กลับไป 3d7d355 ซึ่งเป็นตัวผิด

