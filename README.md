# Tethered UAV — S550 Hexacopter

โครงการพัฒนาอากาศยานไร้คนขับแบบมีสายโยง (Tethered UAV) บนแพลตฟอร์ม **S550 Hexacopter** โดยรับพลังงานหลักจากสถานีภาคพื้นดินผ่านสาย Tether และมีแบตเตอรี่บนอากาศยานเป็นแหล่งพลังงานสำรอง เป้าหมายของโครงการคือการพัฒนาแพลตฟอร์มสำหรับการบินลอยตัวต่อเนื่อง การควบคุมและรับส่ง Telemetry ตลอดจนการเก็บข้อมูลด้านพลังงาน อุณหภูมิ และการสั่นสะเทือนอย่างเป็นระบบ

> **สถานะปัจจุบัน:** กำหนดแพลตฟอร์มหลักเป็น S550 จำนวน 6 มอเตอร์ ร่วมกับมอเตอร์ 920 kV และ Flight Controller รุ่น Pixhawk 2.4.8 ขณะนี้อยู่ในช่วงเตรียมทดสอบการบินด้วยแบตเตอรี่ 4S ก่อนติดตั้งระบบจ่ายไฟผ่านสายโยง พร้อมจัดทำ Mass Budget และ Power Budget จากน้ำหนักและค่ากระแสที่วัดได้จริง

---

## 1. Project Overview

โครงการแบ่งระบบหลักออกเป็น 5 ส่วน ได้แก่

1. **Airframe and Propulsion** — โครงสร้าง S550 มอเตอร์ ESC และใบพัดสำหรับสร้างแรงยก
2. **Tether Power Delivery** — การส่งกำลังไฟฟ้าจากภาคพื้นดินด้วยแรงดัน 48 V DC
3. **Onboard Power Management** — การแปลงแรงดันเป็นบัสไฟฟ้าสำหรับระบบขับเคลื่อนและการจัดการแหล่งจ่ายสำรอง
4. **Flight Control and Telemetry** — การควบคุมการบิน การรับส่งข้อมูล และการบันทึก Flight Log
5. **Measurement and Testing** — การตรวจสอบสมรรถนะทางไฟฟ้า ความร้อน การสั่นสะเทือน และเสถียรภาพการบิน

การเลือกใช้เฟรม S550 สำเร็จรูปเป็นการลดขอบเขตงานสร้างโครงสร้างเมื่อเทียบกับแนวทาง Quadcopter 3D ที่เคยศึกษา ทำให้สามารถมุ่งทรัพยากรไปที่การออกแบบระบบพลังงาน การควบคุม และการทดสอบ Tethered Operation ได้มากขึ้น ทั้งนี้ โครงสร้าง จุดยึดสาย และน้ำหนักบรรทุกยังต้องผ่านการตรวจสอบก่อนใช้งานจริง

## 2. System Architecture

| Subsystem | องค์ประกอบและหน้าที่ |
| :--- | :--- |
| **Ground Control Station (GCS)** | Switching PSU 48 V DC, คอมพิวเตอร์สำหรับใช้งาน Mission Planner หรือ QGroundControl และ Telemetry Radio (433/915 MHz) |
| **Tether and Protection** | สายส่งกำลังไฟฟ้า 48 V, อุปกรณ์ป้องกันกระแสเกิน, ขั้วต่อ และ Strain Relief สำหรับถ่ายแรงดึงเข้าสู่โครงสร้าง |
| **Onboard Power Conversion** | DC-DC Converter สำหรับแปลง 48 V เป็นบัสประมาณ 15.8–16.0 V และ Power Module สำหรับจ่ายไฟให้ Flight Controller |
| **Backup Power and OR-ing** | แบตเตอรี่ LiPo 4S ร่วมกับวงจร Ideal Diode OR-ing เพื่อจัดการการเปลี่ยนแหล่งจ่ายเมื่อไฟจาก Tether ขัดข้อง |
| **Flight Control** | Pixhawk 2.4.8 พร้อมเฟิร์มแวร์ ArduPilot สำหรับควบคุมการบิน รับข้อมูลเซนเซอร์ และบันทึก DataFlash Log |
| **Airframe and Propulsion** | เฟรม S550 แบบ Hexacopter มอเตอร์ 920 kV จำนวน 6 ตัว และใบพัดขนาด 9–10 นิ้ว |

### 2.1 Power Distribution Concept

แนวคิดการจ่ายพลังงานแบ่งเป็น 3 ช่วง:

- **Ground side:** จ่ายไฟจาก Switching PSU ที่แรงดัน 48 V DC ผ่านสาย Tether โดยมีอุปกรณ์ป้องกันและระบบตัดไฟฉุกเฉิน
- **Airborne side:** รับไฟ 48 V และแปลงเป็นแรงดันบัสสำหรับระบบขับเคลื่อนด้วย DC-DC Converter
- **Backup side:** เชื่อมต่อแบตเตอรี่ LiPo 4S ผ่านวงจร OR-ing เพื่อให้มีแหล่งพลังงานสำรองเมื่อแหล่งจ่ายหลักหยุดทำงาน

การส่งกำลังที่ 48 V มีจุดประสงค์เพื่อลดกระแสในสายเมื่อเทียบกับการส่งกำลังที่แรงดันต่ำกว่า สำหรับกำลังไฟฟ้าเท่ากัน กระแสที่ลดลงช่วยลดการสูญเสียในสายซึ่งสัมพันธ์กับ I²R และเปิดโอกาสให้พิจารณาสายที่มีหน้าตัดเล็กลงได้ อย่างไรก็ตาม การเลือกขนาดสายต้องคำนวณจากกำลังไฟ ระยะทาง ความต้านทานสาย แรงดันตก อุณหภูมิ และข้อจำกัดด้านน้ำหนัก ไม่ควรเลือกจากกระแสเพียงค่าเดียว

**ค่าประมาณเบื้องต้นจากแนวคิดการออกแบบ**

- กำลังไฟขณะ Hover ที่คาดการณ์: ประมาณ 500–650 W
- กระแสฝั่งบัส 14.8 V ที่คาดการณ์: ประมาณ 30–45 A
- กระแสฝั่งสาย 48 V ที่คาดการณ์: ประมาณ 10–14 A โดยขึ้นกับประสิทธิภาพของ DC-DC และโหลดจริง
- ขนาดสายที่อยู่ระหว่างพิจารณา: 14–16 AWG

ค่าข้างต้นเป็นค่าประมาณเพื่อใช้วางแผนเท่านั้น ต้องแทนที่ด้วยผลการวัดจากการบินและ Bench Test ก่อนสรุปการเลือกอุปกรณ์

### 2.2 Backup Power and Failover

ระบบสำรองใช้แบตเตอรี่ **LiPo 4S 2,300 mAh** ร่วมกับวงจร **Ideal Diode 60 A จำนวน 2 ชุด** โดยมีเป้าหมายให้แบตเตอรี่รับภาระโหลดได้เมื่อไฟจาก Tether ขัดข้อง โดยไม่ทำให้ระบบควบคุมการบินรีสตาร์ต

ค่าที่กำหนดไว้ในขั้นออกแบบเบื้องต้น:

- DC-DC Output: ประมาณ 15.8–16.0 V
- Backup Battery: LiPo 4S, 2,300 mAh
- Backup OR-ing: Ideal Diode 60 A × 2
- เป้าหมายการสำรองพลังงาน: รักษาการลอยตัวฉุกเฉินอย่างน้อย 3 นาที

แรงดันแบตเตอรี่ สถานะประจุ (SoC) ลำดับการรับโหลด และพฤติกรรมขณะเปลี่ยนแหล่งจ่ายต้องตรวจสอบร่วมกับวงจรจริง การตอบสนองระดับไมโครวินาทีและการไม่รีบูตของ Flight Controller ยังถือเป็นข้อกำหนดที่ต้องทดสอบ ไม่ใช่ผลการทดสอบที่ยืนยันแล้ว นอกจากนี้ต้องตรวจสอบการป้องกันกระแสย้อน การชาร์จแบตเตอรี่ และความเข้ากันได้ของแรงดันก่อนเชื่อมต่อแหล่งจ่ายทั้งสองเข้าด้วยกัน

## 3. Hardware Baseline

| รายการ | รุ่น / ค่าที่กำหนดในปัจจุบัน | สถานะ |
| :--- | :--- | :--- |
| Airframe | S550 Hexacopter, 6 arms | แพลตฟอร์มที่เลือก |
| Motor | 920 kV × 6 | กำหนดรุ่นค่า kV แล้ว; ต้องยืนยันผลกับชุดใบพัดและ ESC |
| Propeller | 9–10 นิ้ว | อยู่ระหว่างเลือกจากผลทดสอบ |
| Flight Controller | Pixhawk 2.4.8 | แพลตฟอร์มควบคุมที่เลือก |
| Firmware | ArduPilot | ซอฟต์แวร์ควบคุมที่วางแผนใช้ |
| FC Power Module | PM02 V3.2 (Analog) | เป้าหมายเอาต์พุต 5.2 V / 3 A; ตรวจสอบสเปกและการตั้งค่าเซนเซอร์ก่อนใช้งาน |
| Main DC-DC | 48 V → 15.8–16.0 V, เป้าหมาย 60 A ขึ้นไป | ยังต้องเลือกรุ่นและทดสอบภายใต้โหลด |
| Power OR-ing | Ideal Diode 60 A × 2 | ต้องตรวจสอบวงจรและทดสอบ Failover |
| Backup Battery | LiPo 4S 2,300 mAh | กำหนดเป็นเป้าหมายการออกแบบ |

### 3.1 Mass and Power Constraints

เกณฑ์การออกแบบเบื้องต้นกำหนดอัตราส่วนแรงขับสูงสุดต่อน้ำหนักรวม (Thrust-to-Weight Ratio) ไม่น้อยกว่า **2:1** และตั้งเป้าควบคุมน้ำหนักพร้อมบิน (AUW) ประมาณ **3.0–3.5 kg** โดยต้องนับน้ำหนักของอุปกรณ์ที่ติดตั้งบนอากาศยานและส่วนของสาย Tether ที่แขวนอยู่ในอากาศด้วย

การประเมินต้องใช้ข้อมูลจริงจากการชั่งน้ำหนักและทดสอบแรงขับ ไม่ควรใช้ค่าแรงขับจากข้อมูลผู้ผลิตเพียงอย่างเดียวในการยืนยันความสามารถในการบิน

กรอบการคำนวณที่ใช้จัดทำงบประมาณ:

- **AUW** = น้ำหนักเฟรม + มอเตอร์/ESC/ใบพัด + Flight Controller + ระบบจ่ายไฟ + แบตเตอรี่สำรอง + Payload + สาย Tether ส่วนที่ลอยอยู่
- **Power**: P = V × I
- **Cable loss**: P_loss = I² × R
- **Thrust-to-Weight Ratio** = แรงขับรวมสูงสุด ÷ น้ำหนักรวมพร้อมบิน

ผลจากการคำนวณควรบันทึกสมมติฐาน หน่วย และแหล่งที่มาของค่าทุกตัว เพื่อให้สามารถตรวจสอบและปรับปรุงงบประมาณได้เมื่อมีผลทดสอบจริง

## 4. Development and Verification Plan

ลำดับการทำงานจัดตามความพร้อมและความเสี่ยงของระบบ โดยเริ่มจากยืนยันการบินด้วยแบตเตอรี่ก่อนเพิ่มความซับซ้อนของระบบ Tether

| Stage | งานหลัก | เกณฑ์ / ผลลัพธ์ที่ต้องได้ | สถานะ |
| :--- | :--- | :--- | :--- |
| **A — Design & Bench Test** | จัดทำ Mass/Power Budget, เลือก DC-DC, ออกแบบวงจรป้องกันและ OR-ing และทดสอบระบบจ่ายไฟบนโต๊ะ | ได้ค่าแรงดัน กระแส แรงดันตก อุณหภูมิ และ BOM ที่ผ่านการตรวจสอบ | กำลังดำเนินการ |
| **B — Battery-only Flight** | ประกอบ S550, Pixhawk 2.4.8, PM02 และ Telemetry; ทดสอบบินด้วยแบตเตอรี่ 4S | ได้ค่ากระแส Hover, เสถียรภาพการบิน, Vibration และพฤติกรรมการลงจอด | กำลังเตรียม |
| **C — Low-height Tether Test** | ติดตั้งระบบจ่ายไฟและ Strain Relief; ทดสอบ Tethered Hover ระดับต่ำและตรวจสอบ Failover | ยืนยันการทำงานร่วมกันของระบบไฟฟ้าและระบบควบคุมภายใต้เงื่อนไขทดสอบที่กำหนด | ยังไม่เริ่ม |
| **D — Formal Hover Test** | ทดสอบการลอยตัวต่อเนื่องในพื้นที่ควบคุม พร้อมบันทึก Flight Log และอุณหภูมิ | Dataset สำหรับประเมินความเสถียรและสมรรถนะระยะยาว | ยังไม่เริ่ม |
| **E — Repeatability** | ทดสอบซ้ำโดยเปลี่ยนความยาวสายหรือ Payload จำลอง | ประเมินความแปรปรวน ความสามารถในการทำซ้ำ และข้อจำกัดของระบบ | ยังไม่เริ่ม |

### 4.1 Test Conditions to Be Confirmed

- Battery-only Flight: ใช้ยืนยันค่าพื้นฐานของระบบขับเคลื่อนและการควบคุมก่อนติดตั้ง Tether
- Low-height Tether: เป้าหมายเบื้องต้น 0.5–1 m และช่วงทดสอบสั้น 2–5 นาที ภายใต้พื้นที่ควบคุมและมาตรการความปลอดภัยที่เหมาะสม
- Formal Hover: แผนเดิมกำหนดช่วงเวลา 10, 30 และสูงสุด 60 นาที
- Test Height: ต้องยืนยันเป้าหมายสุดท้ายระหว่าง 3–5 m และ 5–10 m ให้สอดคล้องกับ Proposal และข้อจำกัดของสถานที่
- Vibration: ใช้ข้อมูล VIBE จาก ArduPilot ประกอบการประเมิน โดยเกณฑ์ยอมรับต้องกำหนดจากการตรวจสอบระบบและเอกสารอ้างอิงที่เกี่ยวข้อง ไม่ใช้ค่าตัวเลขเพียงค่าเดียวแทนการประเมินทั้งหมด

## 5. Instrumentation and Data Logging

ข้อมูลจากการทดสอบจะใช้เปรียบเทียบผลระหว่างการบินด้วยแบตเตอรี่และการจ่ายไฟผ่าน Tether รวมถึงใช้ตรวจสอบความผิดปกติของระบบ

| Parameter | วิธีการเก็บข้อมูล |
| :--- | :--- |
| แรงดันไฟฟ้า (Voltage) | วัดฝั่ง PSU และบันทึกค่าจาก Power Module / DataFlash Log |
| กระแสไฟฟ้า (Current) | บันทึกค่า Curr จาก Pixhawk และวัดฝั่ง 48 V ด้วย Clamp Meter |
| แรงดันตก (Voltage Drop) | เปรียบเทียบแรงดันต้นทางและปลายทางภายใต้โหลดเดียวกัน |
| อุณหภูมิ (Temperature) | ตรวจวัดมอเตอร์ ESC, DC-DC และ Ideal Diode ด้วย Thermal Camera หรือเซนเซอร์ NTC/ESP32 |
| การสั่นสะเทือน (Vibration) | วิเคราะห์ค่า VIBE แกน X, Y และ Z จาก Accelerometer |
| สถานะการบิน (Flight State) | บันทึก Roll, Pitch, Yaw, Altitude และ Throttle Output |
| เหตุการณ์ผิดปกติ | ระบุเวลาและเหตุการณ์ เช่น แรงดันตก การเปลี่ยนแหล่งจ่าย หรือการแจ้งเตือนจาก Flight Controller |

ไฟล์ DataFlash Log ของ ArduPilot จะใช้รูปแบบ `.bin` และสามารถส่งออกข้อมูลที่จำเป็นเป็น `.csv` เพื่อวิเคราะห์เพิ่มเติม ควรบันทึกวันเวลา เงื่อนไขการทดสอบ ความยาวสาย น้ำหนัก AUW รุ่นอุปกรณ์ และการตั้งค่าที่ใช้ทุกครั้ง เพื่อให้ผลการทดลองสามารถตรวจสอบย้อนกลับได้

## 6. Safety and Risk Controls

การทดสอบเกี่ยวข้องกับใบพัดหมุน ระบบไฟฟ้ากำลัง และแบตเตอรี่ LiPo จึงต้องประเมินความเสี่ยงของแต่ละขั้นก่อนดำเนินการ

1. **Electrical Protection:** กำหนดพิกัดสาย ขั้วต่อ ฟิวส์หรือเบรกเกอร์ และอุปกรณ์ป้องกันให้เหมาะสมกับแรงดันและกระแสสูงสุดของระบบ
2. **Transient and Noise Protection:** พิจารณาติดตั้ง Low-ESR Capacitor บนบัสแรงดันต่ำตามพิกัดแรงดันและคำแนะนำของอุปกรณ์ โดยค่าตั้งต้นที่อยู่ระหว่างพิจารณาคือ 1,000–2,200 µF
3. **Strain Relief:** ยึดสาย Tether เข้ากับโครงสร้างบริเวณใกล้จุดศูนย์ถ่วง (CG) เพื่อไม่ให้แรงดึงถ่ายไปยังขั้วต่อหรือแผงวงจร
4. **Emergency Shutdown:** จัดให้มี E-Stop หรือ DC Circuit Breaker ฝั่งสถานีภาคพื้นดินที่เหมาะกับระบบ 48 V
5. **Propulsion Safety:** ตรวจสอบการยึดมอเตอร์ ใบพัด แขน และจุดเชื่อมต่อก่อนจ่ายกำลังทุกครั้ง พร้อมจำกัดพื้นที่เข้าถึงระหว่างทดสอบ
6. **Thermal Monitoring:** ตรวจสอบอุณหภูมิของ ESC, มอเตอร์, DC-DC และวงจร OR-ing ระหว่าง Bench Test และการทดสอบภายใต้โหลด
7. **Controlled Flight Test:** ทดสอบในพื้นที่ที่ได้รับอนุญาต มีเขตกั้นหรือระยะปลอดภัย และมีขั้นตอนยุติการทดสอบที่ชัดเจน

การทดสอบ Failover ต้องเริ่มจากการทดสอบบนโต๊ะและการจำลองโหลดก่อนพิจารณาทดสอบกับอากาศยานจริง ห้ามใช้การตัดไฟกลางอากาศเป็นการทดสอบขั้นแรก

## 7. Repository Structure

```text
.
├── README.md       # ภาพรวม สถาปัตยกรรม และสถานะโครงการ
├── docs/           # Current project plan, subsystem plans, references and test records
├── archive/        # Preserved legacy design documents
├── hardware/       # Circuit, PCB, CAD และ Bill of Materials
├── software/       # Source code และ ArduPilot parameters/configuration
├── tests/          # Test procedures, logs และ analysis scripts
└── data/           # ข้อมูลทดลองที่อนุญาตให้เผยแพร่ใน repository
```

ควรแยกเอกสารการออกแบบ ข้อมูลการทดสอบ และไฟล์ต้นฉบับของฮาร์ดแวร์ออกจากกันอย่างชัดเจน ไฟล์ผลการทดลองขนาดใหญ่หรือข้อมูลที่ยังไม่ผ่านการคัดกรองไม่ควรเพิ่มลง Git โดยตรง

เอกสารที่เกี่ยวข้อง:
- [Project Work Plan and Timeline](docs/project-work-plan.md)
- [Wireless Inter-Node Communication Plan](docs/wireless-inter-node-communication.md)
- [Legacy Quadcopter Design Archive](archive/legacy-design/README.md)
- [References](docs/references.md)

## 8. Wireless Inter-Node Communication Payload

The project is also planning a wireless communication function in which the tethered UAV hovers in a stationary position and carries an airborne communication node. Multiple devices deployed at different ground locations will act as other nodes in the network. The intended system-level function is to support communication and data exchange between nodes, with the airborne node helping to support communication or data forwarding where appropriate.

The current concept includes text messages and digital file exchange, including images. Video transfer may be evaluated later depending on the selected hardware and measured network performance. The communication payload is separate from the UAV flight-control and telemetry system.

At this planning stage, no communication module, wireless protocol, network topology, or routing method has been selected. These decisions will be made during detailed design.

See [Wireless Inter-Node Communication Plan](docs/wireless-inter-node-communication.md) for the current concept, intended functions, evaluation items, and next steps.

## 9. Open Engineering Items

ประเด็นต่อไปนี้ต้องได้รับการยืนยันก่อนสรุปแบบและเข้าสู่การทดสอบขั้นถัดไป

- **Propulsion Validation:** ยืนยันรุ่นมอเตอร์ ESC และใบพัด รวมถึงแรงขับและกระแสจากการทดสอบจริง
- **Mass Budget:** ชั่งน้ำหนักอุปกรณ์ทุกชิ้นและคำนวณน้ำหนักสาย Tether ส่วนที่รับน้ำหนักขณะบิน
- **DC-DC Selection:** เลือกรุ่นที่รองรับแรงดันขาเข้า 48 V กำลังต่อเนื่อง กระแสขาออก การระบายความร้อน และน้ำหนักตามข้อกำหนด
- **Power OR-ing:** ตรวจสอบ topology, reverse-current protection, transient response และพฤติกรรมของ Flight Controller ขณะสลับแหล่งจ่าย
- **Tether Specification:** ยืนยันชนิดสาย ขนาดตัวนำ ความยาว ขั้วต่อ การรับแรงดึง และแรงดันตก
- **Measurement System:** สรุปวิธีวัดอุณหภูมิและอัตราการบันทึกข้อมูลให้เหมาะกับระยะเวลาทดสอบ
- **Test Envelope:** ยืนยันความสูง พื้นที่ทดสอบ ระยะเวลาทดสอบ และขั้นตอนยุติการทดสอบให้สอดคล้องกับข้อกำหนดของสถานที่
- **Project Documentation:** ระบุผู้รับผิดชอบแต่ละระบบย่อยและกำหนด License ของ Repository

## License

ยังไม่ได้กำหนด License กรุณาอย่านำเนื้อหาใน Repository ไปใช้ต่อจนกว่าจะมีการเลือก License อย่างชัดเจน
