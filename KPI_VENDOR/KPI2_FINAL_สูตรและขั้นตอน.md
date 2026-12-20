# KPI2_FINAL การ์ดสามกล่อง ลดมาก ขยับน้อย เพิ่ม (ใช้คอลัมน์ LEASE_AMOUNT_PERCENT_CHANGE)

การ์ดเดียวที่บอกว่างานต่อสัญญา "ค่าเช่าเปลี่ยนเท่าไหร่" แบ่ง 9 กลุ่มใน 3 กล่อง ตัวเลขใหญ่คือคะแนนเฉลี่ย 1 ถึง 3 (ไม่นับงานที่ไม่มีข้อมูล)

ตรวจแล้วบน Power BI Desktop (18/12/2026) ด้วยข้อมูลทดสอบ: สูตรทั้ง 4 ตัวคำนวณถูกทุกขอบ (รวมค่าว่างและ -100) ป้าย ▼ ▲ ≈ ≤ > แสดงในการ์ดปกติ ตัวเลขใหญ่กับเปอร์เซ็นต์ของกล่องตรงกับที่คิดมือ

ทำเป็นชุดใหม่ ไม่แตะ KPI2, KPI2_CATEGORY, KPI2_PCT_PER_MONTH, Avg KPI2 เดิม (ไฟล์ 4_KPI2_ค่าเช่าต่อเดือน.md) การ์ด KPI2 เดิมใช้งานต่อได้ตามปกติ

## ทางลัด ดูการ์ดสำเร็จรูปก่อน แล้วก็อปไปวาง

1. โหลดไฟล์แม่แบบ KPI1_TEMPLATE (ไฟล์ 5_ไฟล์แม่แบบ_KPI1.zip ในโฟลเดอร์นี้) แตก zip แล้วดับเบิลคลิก `KPI1_TEMPLATE.pbip` (ข้อมูลว่าง ไม่ต้องกด Refresh การ์ดอาจขึ้นว่าง ไม่ใช่ข้อผิดพลาด)
2. เปิดหน้า **KPI2 final (9 groups)** มีการ์ดหนึ่งใบกับ Status Timeline สามสีใต้การ์ด (ขั้น 6) ตั้งค่าไว้ครบแล้ว (ตัวกรองวิชวลของการ์ดไม่เอา No Data ของ Timeline ไม่เอา Blank)
3. คลิกการ์ด กด Ctrl+C แล้วสลับไปไฟล์จริง สร้างหน้าใหม่ กด Ctrl+V
4. การ์ดจะใช้ได้เมื่อไฟล์จริงมี **คอลัมน์ 3 ตัวกับ measure 1 ตัวชื่อตรงเป๊ะ** (ขั้น 3 ข้างล่าง) และนำเข้าวิชวล kpiStatusCard 0.2.53.0 แล้ว (โฟลเดอร์ 1_วิชวล) ชื่อไม่ตรงการ์ดจะขึ้นกากบาท

## ขั้น 1 กติกาคะแนน 9 กลุ่ม

P คือ LEASE_AMOUNT_PERCENT_CHANGE ปัดเป็น 2 ตำแหน่งทศนิยมก่อนเทียบ หน่วยเป็นเปอร์เซ็นต์ (5 = 5%) เครื่องหมาย **≤ แปลว่าไม่เกิน** **> แปลว่ามากกว่า** แต่ละแถวเริ่มต่อจากแถวบนในกล่องเดียวกัน (เช่น ▼ ≤10% คือลดมากกว่า 5 ถึงไม่เกิน 10)

| เลข | ป้ายในกล่อง | เงื่อนไขของ P | กล่อง | คะแนน |
|---|---|---|---|---|
| 1 | ▼ >20% | P < -20 | ซ้าย (เขียว) ▼ Down 5%+ | 3 |
| 2 | ▼ ≤20% | -20 ≤ P < -10 | ซ้าย | 3 |
| 3 | ▼ ≤10% | -10 ≤ P < -5 | ซ้าย | 3 |
| 4 | ▼ ≤5% | -5 ≤ P < 0 | กลาง (อำพัน) ≈ Little change | 2 |
| 5 | No Change | P = 0 | กลาง | 2 |
| 6 | ▲ ≤3% | 0 < P ≤ 3 | กลาง | 2 |
| 7 | ▲ ≤5% | 3 < P ≤ 5 | ขวา (แดง) ▲ Up 3%+ | 1 |
| 8 | ▲ ≤10% | 5 < P ≤ 10 | ขวา | 1 |
| 9 | ▲ >10% | P > 10 | ขวา | 1 |
| 99 | No Data | P ว่าง หรือ P = -100 (ไม่มียอดค่าเช่าใหม่) | ไม่แสดง | 0 ไม่นับในค่าเฉลี่ย |

**คะแนนแบบนี้ต่างจาก KPI2 เดิม ตรง ๆ ไม่เท่ากัน** KPI2 เดิมให้ 3 เมื่อ P ไม่เกิน 3 (ลดทุกระดับ เท่าเดิม และขึ้นไม่เกิน 3% ได้ 3 หมด) ให้ 2 เมื่อ P เกิน 3 ถึง 5 และให้ 1 เมื่อ P เกิน 5 แบบสามกล่องนี้ให้คะแนนตามกลุ่ม คือ ลดมากกว่า 5% ได้ 3, ช่วงลดไม่เกิน 5% ถึงขึ้นไม่เกิน 3% ได้ 2, ขึ้นเกิน 3% ได้ 1 และงาน P = -100 ถือเป็น No Data (เดิมนับเป็น Decreased ได้ 3) ค่าเฉลี่ยของสองแบบจึงเทียบกันไม่ได้ ถ้าต้องการคะแนนเท่า KPI2 เดิม ดูภาคผนวก

## ขั้น 2 ตรวจคอลัมน์ LEASE_AMOUNT_PERCENT_CHANGE ก่อนวางสูตร (ห้ามข้าม)

สูตรสมมติว่าคอลัมน์นี้เป็น **ตัวเลข** และ **หน่วยเป็นเปอร์เซ็นต์ (5 = 5%)**

**2.1 ชนิดข้อมูล** คลิกคอลัมน์ในแผง Data ดู Column tools > Data type ต้องเป็น Decimal number หรือ Fixed decimal number ถ้าเป็น Text ให้หยุดแล้วแจ้ง

**2.2 หน่วย** Table tools > New measure วางสูตรชั่วคราวนี้ แล้วลงใส่ Card ดูข้อความที่ได้

```dax
CHECK_PCT_UNIT =
"Min " & FORMAT ( MIN ( 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE] ), "0.####" )
    & " | Max " & FORMAT ( MAX ( 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE] ), "0.####" )
    & " | 0 to 1 exclusive: "
    & COUNTROWS ( FILTER ( 'RENEW CONTRACT TASK', 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE] > 0 && 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE] < 1 ) )
    & " | 1 or more: "
    & COUNTROWS ( FILTER ( 'RENEW CONTRACT TASK', 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE] >= 1 ) )
    & " | exactly -100: "
    & COUNTROWS ( FILTER ( 'RENEW CONTRACT TASK', 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE] = -100 ) )
```

- Min เป็น **-100** (และกลุ่ม "1 or more" มากกว่ากลุ่ม "0 to 1 exclusive" มาก) = เป็นเปอร์เซ็นต์ ไปขั้น 3 ได้เลย
- Min เป็น **-1** (และกลุ่ม "0 to 1 exclusive" เยอะ ส่วน "1 or more" น้อยมาก) = เป็นเศษส่วน (0.05 คือ 5%) ให้แก้บรรทัด `VAR PctChange` ของ KPI2_FINAL_LEVEL_SORT ตัวเดียวเป็น `VAR PctChange = IF ( ISBLANK ( RawPct ), BLANK (), ROUND ( RawPct * 100, 2 ) )` ส่วน KPI2_FINAL อ่านจากเลขกลุ่ม ไม่ต้องแก้
- คอลัมน์ที่ตั้ง Format เป็น % จะโชว์ 5% แต่ค่าจริงคือ 0.05 ให้ตัดสินจากตัวเลข Min ในข้อความนี้ ไม่ใช่จากที่ตาเห็นในตาราง

**2.3 งานที่ P เท่ากับ -100 พอดี** (ตัวเลข "exactly -100" ในข้อความข้างบน) สูตรนี้นับเป็น No Data ถ้าในคอลัมน์จริง -100 หมายถึงค่าเช่าลดลงจริงทั้งหมด ให้แก้บรรทัดแรกของ SWITCH ใน KPI2_FINAL_LEVEL_SORT เป็น `ISBLANK ( PctChange ), 99,`

ตรวจเสร็จ ลบ measure CHECK_PCT_UNIT ทิ้ง

## ขั้น 3 วางสูตร 4 ตัว ตามลำดับนี้ (ตัวหลังอ้างตัวก่อน)

ตาราง RENEW CONTRACT TASK ถ้ายังไม่มีคอลัมน์ `LEASE_AMOUNT_PERCENT_CHANGE` ให้ใส่ในขั้นตอนโหลดข้อมูล (Power Query) ก่อน (ชนิด Decimal number) คอลัมน์ 3 ตัว: Table tools > New column วางสูตรทั้งก้อนทับในแถบสูตร กด Enter ส่วน measure: Table tools > New measure

### 3.1 คอลัมน์ KPI2_FINAL_LEVEL_SORT (เลขกลุ่ม 1 ถึง 9, 99 = No Data)

```dax
KPI2_FINAL_LEVEL_SORT =
VAR RawPct = 'RENEW CONTRACT TASK'[LEASE_AMOUNT_PERCENT_CHANGE]
VAR PctChange = IF ( ISBLANK ( RawPct ), BLANK (), ROUND ( RawPct, 2 ) )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( PctChange ) || PctChange = -100, 99,
        PctChange < -20, 1,
        PctChange < -10, 2,
        PctChange < -5, 3,
        PctChange < 0, 4,
        PctChange = 0, 5,
        PctChange <= 3, 6,
        PctChange <= 5, 7,
        PctChange <= 10, 8,
        9
    )
```

### 3.2 คอลัมน์ KPI2_FINAL_LEVEL (ป้ายระดับที่การ์ดใช้ ต้องวางหลัง 3.1)

ชื่อระดับแบ่งสองท่อนด้วย ` | ` ท่อนหน้าคือป้ายในกล่อง ท่อนหลังคือข้อความหัวกล่อง การ์ดใช้ข้อความหัวกล่องจัดระดับเข้ากล่อง แล้วตัดท่อนนั้นออกจากป้าย อย่าแก้ตัวอักษรในสูตรนี้โดยไม่แก้ช่อง Zones ในขั้น 4 ให้ตรงกัน พิมพ์ ▼ ▲ ≈ ≤ ได้ด้วยการก็อปจากไฟล์นี้

```dax
KPI2_FINAL_LEVEL =
SWITCH (
    'RENEW CONTRACT TASK'[KPI2_FINAL_LEVEL_SORT],
    1, "▼ >20% | ▼ Down 5%+",
    2, "▼ ≤20% | ▼ Down 5%+",
    3, "▼ ≤10% | ▼ Down 5%+",
    4, "▼ ≤5% | ≈ Little change",
    5, "No Change | ≈ Little change",
    6, "▲ ≤3% | ≈ Little change",
    7, "▲ ≤5% | ▲ Up 3%+",
    8, "▲ ≤10% | ▲ Up 3%+",
    9, "▲ >10% | ▲ Up 3%+",
    "No Data"
)
```

ตั้ง Sort by column: คลิกคอลัมน์ KPI2_FINAL_LEVEL > Column tools > Sort by column > KPI2_FINAL_LEVEL_SORT (ถ้า error ให้เช็กว่าสองคอลัมน์ขึ้นจำนวน distinct values เท่ากันที่แถบล่างของจอ ตัวเลขนี้ต้องเท่ากัน 1 ป้ายต่อ 1 เลข)

### 3.3 คอลัมน์ KPI2_FINAL (คะแนน คิดจากเลขกลุ่ม)

```dax
KPI2_FINAL =
VAR LevelNo = 'RENEW CONTRACT TASK'[KPI2_FINAL_LEVEL_SORT]
RETURN
    SWITCH (
        TRUE (),
        LevelNo = 99, 0,
        LevelNo <= 3, 3,
        LevelNo <= 6, 2,
        1
    )
```

### 3.4 measure Avg KPI2_FINAL (ค่าเฉลี่ยคะแนน ไม่นับ No Data) ตั้ง Format เป็น 0.00

```dax
Avg KPI2_FINAL =
AVERAGEX (
    FILTER ( 'RENEW CONTRACT TASK', 'RENEW CONTRACT TASK'[KPI2_FINAL_LEVEL] <> "No Data" ),
    'RENEW CONTRACT TASK'[KPI2_FINAL]
)
```

### 3.5 measure Jobs (ถ้าไฟล์จริงมีอยู่แล้ว ข้ามได้) ตั้ง Format เป็น #,0

```dax
Jobs =
COUNT ( 'RENEW CONTRACT TASK'[SAR_TASK_NO] )
```

## ขั้น 4 ค่าตั้งการ์ด (ถ้าไม่ได้ก็อปจากแม่แบบ)

เพิ่มการ์ด KPI (วิชวล Status Card รุ่น 0.2.53.0 ตัวเดียวกับ KPI1) ลากฟิลด์ลงช่อง

| ช่องของการ์ด | ฟิลด์ที่ลาก |
|---|---|
| Value | measure `Avg KPI2_FINAL` |
| Breakdown value | measure `Jobs` |
| Levels | คอลัมน์ `KPI2_FINAL_LEVEL` (ช่องเดียวใช้ได้ทุกรุ่นของ Power BI ไม่ต้องย้ายช่อง ไม่ต้องตั้งเรื่องยอดรวม การ์ดเห็นว่ามี Jobs จึงคิดค่าเฉลี่ยถ่วงด้วย Jobs เอง) |

ไม่ใส่ฟิลด์ในช่อง Segments per level แผง Filters > Filters on this visual > ลาก `KPI2_FINAL_LEVEL` ใส่ > Basic filtering ติ๊กทุกระดับยกเว้น **No Data**

Format > Breakdown (พิมพ์เฉพาะข้อความในเครื่องหมาย ` ` ตัวพิมพ์เล็กใหญ่และสัญลักษณ์ตามนี้ ไม่มีวรรคหลังจุลภาค)

| ช่อง | ค่า |
|---|---|
| Show breakdown bars | On |
| Mode | Amount by level |
| Bar shape | Colored zones, levels listed under each |
| Bar colors | Good to bad colors |
| Zones (text in level names, left to right) | ไม่ต้องใส่ก็ได้ ถ้าชื่อระดับมีคำหลัง `\|` การ์ดจัดกล่องเองตาม Sort by (ทดสอบบน Desktop 19/12/2026 ว่างกับพิมพ์ครบได้ตัวเลขเท่ากันทุกกล่อง) หรือพิมพ์ `▼ Down 5%+,≈ Little change,▲ Up 3%+` ก็ได้ |
| Zone captions | เว้นว่าง (หัวกล่องใช้ข้อความหลัง `\|` ของชื่อระดับ หรือข้อความ Zones ถ้าพิมพ์ไว้) |
| Shade rows light to dark | On |
| Shade start per zone (dark or light, left to right) | `dark,dark,dark` |
| Amount mode order | Level list order |
| Rating preset | Custom |
| Level names, best first (order and rating) | `▼ >20% | ▼ Down 5%+,▼ ≤20% | ▼ Down 5%+,▼ ≤10% | ▼ Down 5%+,▼ ≤5% | ≈ Little change,No Change | ≈ Little change,▲ ≤3% | ≈ Little change,▲ ≤5% | ▲ Up 3%+,▲ ≤10% | ▲ Up 3%+,▲ >10% | ▲ Up 3%+` |
| Show total note | Off |

Format > Display: Show summary sentence = Off, Card title = `KPI2 Rental Change (Lease)` ขนาดการ์ดกว้างอย่างน้อย 760 (แคบกว่านี้การ์ดตกเป็นแท่งเดียว) สูง 320 ขึ้นไป สีกล่องตามตำแหน่ง ซ้ายเขียว กลางอำพัน ขวาแดง (Format > Status colors)

ขนาดตัวอักษรกับกล่อง: Format > Display มี Text and box size (%) ช่วง 50 ถึง 300 ปรับค่าเดียวขยายทั้งการ์ดตามสัดส่วน (150 คือใหญ่ขึ้นครึ่งเท่า) และ Grow with the visual (Auto) เปิดเป็นค่าเริ่มต้น การ์ดใหญ่ตัวอักษรใหญ่ตามเอง สูงสุด 1.8 เท่า ถ้าอยากได้ขนาดเดิมทุกจุดให้ปิด Auto

## ขั้น 5 สิ่งที่ต้องเห็นเมื่อเสร็จ

1. สามกล่อง หัวกล่อง ▼ Down 5%+ , ≈ Little change , ▲ Up 3%+ แต่ละกล่องมี 3 แถวสูงเท่ากัน ป้ายในแถวเป็นสัญลักษณ์กับช่วงอย่างเดียว (ไม่มีคำ Green Yellow Red) ไม่มีกล่องเทา
2. ตัวเลขใหญ่ เท่ากับการ์ด Card ธรรมดาของ Power BI ที่ใส่ `Avg KPI2_FINAL` (Format 0.00) วางหน้าเดียวกัน ใช้ตัวกรองเดียวกัน ตรวจ 4 สภาพ: ไม่กดอะไร, คลิกแถวในกล่องซ้าย (ต้องได้ 3.00), คลิกแถวในกล่องกลาง (ต้องได้ 2.00), คลิกแถวในกล่องขวา (ต้องได้ 1.00)
3. ตัวเลขใหญ่ต้องอยู่ระหว่าง 1 ถึง 3 ถ้าได้ใหญ่กว่า 3 แปลว่าช่อง Breakdown value ว่างหรือไม่ได้ใส่ Jobs (การ์ดจึงรวมระดับเป็นผลบวก) ใส่ `Jobs` ในช่อง Breakdown value แล้วจะกลับมาอยู่ระหว่าง 1 ถึง 3
4. ผลรวมจำนวนงานของสามกล่องเท่ากับ Jobs ของการ์ดธรรมดาที่กรอง `KPI2_FINAL_LEVEL` ไม่เอา No Data
5. สุ่มงานหนึ่งงาน คิดมือจากยอดที่ใช้คำนวณ LEASE_AMOUNT_PERCENT_CHANGE (สูตรทั่วไปคือ ((ยอดใหม่ ÷ ยอดเก่า) - 1) x 100 ถ้าคอลัมน์นั้นคิดแบบอื่นให้ใช้สูตรของคอลัมน์นั้น) เทียบกับค่าในคอลัมน์ แล้วดูว่ากลุ่มกับคะแนนตรงตารางในขั้น 1

ถ้าข้อใดไม่ตรง หยุดแล้วส่งภาพหน้าจอให้ตรวจ ห้ามแก้สูตรเอง

## ขั้น 6 Timeline K2 สามสีตามกล่องของการ์ด (ไม่ทำก็ได้ ใช้วิชวล Status Timeline ตัวเดิม ไม่ต้อง import ใหม่)

ทำให้แต่ละช่องของ Timeline ถูกระบายตามกล่องของการ์ด KPI2_FINAL: เขียว = ▼ Down 5%+ , เหลือง = ≈ Little change , แดง = ▲ Up 3%+ (ชุดสีอ่อนเดียวกับ Timeline K1) งานที่ No Data (กลุ่ม 99) ไม่มีสี ซ่อนไว้ ต้องมีคอลัมน์ KPI2_FINAL_LEVEL_SORT จากขั้น 3.1 ก่อน วางตามลำดับนี้ (ตัวหลังอ้างตัวก่อน)

ตรวจแล้วบน Power BI Desktop (18/12/2026) ด้วยข้อมูลทดสอบ 30 แถว: สูตรทั้ง 3 ตัวไม่มี error, ป้ายกับเลขเรียงจับคู่กัน 1 ต่อ 1 (DISTINCTCOUNT ของสองคอลัมน์เท่ากัน), จำนวนงานต่อเดือนต่อกล่องตรงกับที่คิดคนละวิธีครบ 12 ช่อง, Timeline วาดสามสีและไม่มีแถว Blank

### 6.1 คอลัมน์ KPI2_ZONE_GROUP_SORT (เลขเรียงกล่อง)

ใช้เป็น Sort by column ของ KPI2_ZONE_GROUP งาน No Data ได้ค่าว่าง (ว่างทั้งสองคอลัมน์ ป้ายว่างคู่กับเลขว่าง ยังเป็น 1 ป้ายต่อ 1 เลข)

```dax
KPI2_ZONE_GROUP_SORT =
VAR LevelNo = 'RENEW CONTRACT TASK'[KPI2_FINAL_LEVEL_SORT]
RETURN
    SWITCH ( TRUE (),
        LevelNo = 99, BLANK (),
        LevelNo <= 3, 1,
        LevelNo <= 6, 2,
        3 )
```

### 6.2 คอลัมน์ KPI2_ZONE_GROUP แล้วตั้ง Sort by column = KPI2_ZONE_GROUP_SORT

ชื่อกล่อง 3 ค่า ตรงกับหัวกล่องของการ์ด (แถวที่ No Data ได้ค่าว่าง)

```dax
KPI2_ZONE_GROUP =
VAR LevelNo = 'RENEW CONTRACT TASK'[KPI2_FINAL_LEVEL_SORT]
RETURN
    SWITCH ( TRUE (),
        LevelNo = 99, BLANK (),
        LevelNo <= 3, "▼ Down 5%+",
        LevelNo <= 6, "≈ Little change",
        "▲ Up 3%+" )
```

ตั้ง Sort by column: คลิกคอลัมน์ KPI2_ZONE_GROUP > Column tools > Sort by column > KPI2_ZONE_GROUP_SORT (ถ้า error ให้เช็กว่าสองคอลัมน์ขึ้นจำนวน distinct values เท่ากันที่แถบล่างของจอ ต้องเท่ากัน 1 ป้ายต่อ 1 เลข)

### 6.3 measure K2 Zone Color

สีของแต่ละกล่อง ใช้ในช่อง Group color ของ Timeline โซนที่ไม่รู้จักได้สีเทา

```dax
K2 Zone Color =
SWITCH ( SELECTEDVALUE ( 'RENEW CONTRACT TASK'[KPI2_ZONE_GROUP] ),
    "▼ Down 5%+", "#63BE7B",
    "≈ Little change", "#FFEB84",
    "▲ Up 3%+", "#F8696B",
    "#BFBFBF" )
```

### 6.4 ช่องของ Timeline (ลากฟิลด์ใส่ 4 ช่อง)

| ช่อง | ใส่ |
|---|---|
| Date or month | **ใช้ช่องวันที่เดิมของ Timeline K2 ในไฟล์จริง (K2 Monthly Contract Completion) ไม่ต้องเปลี่ยน** (ในไฟล์แม่แบบใช้คอลัมน์ COMPLETED_MONTH คือวันที่ 1 ของเดือนที่สัญญาเสร็จ เพราะไฟล์แม่แบบไม่มีช่องวันที่เดิมของไฟล์จริง) |
| Status or group | KPI2_ZONE_GROUP |
| Value | Jobs (ถ้าของเดิมเป็น Count of SAR_TASK_NO ใช้ต่อได้) |
| Group color | K2 Zone Color (กดไอคอน fx ของช่อง แล้วเลือก measure) |

**ซ่อน Blank:** ช่องเทาหรือแถว (Blank) = งาน No Data ซ่อนที่ Filters on this visual > KPI2_ZONE_GROUP > Advanced filtering เลือก "is not blank" (หรือ Basic filtering ติ๊ก (Blank) ออก)

เรียงเขียวบนสุดถึงแดงล่างสุดด้วย Sort by column ของ 6.2 ถ้าเรียงไม่ตรง ตรวจว่าวางสูตร 6.1 ก่อนแล้วค่อยตั้ง Sort by

**ข้อควรรู้:** งานที่ยังไม่มีวันเสร็จสัญญา (ช่องเดือนว่าง) ไม่ขึ้นใน Timeline แต่ยังนับในการ์ด ผลรวมใน Timeline จึงอาจน้อยกว่าการ์ด เป็นเรื่องข้อมูลไม่ใช่นับผิด

## ภาคผนวก คะแนนตามเกณฑ์ KPI2 เดิม (ใช้เมื่อต้องเทียบกับ KPI2 เดิมได้)

เปลี่ยนเฉพาะคอลัมน์ KPI2_FINAL เป็นสูตรนี้ (ที่เหลือเหมือนเดิมทุกอย่าง) คะแนนจะเท่าเกณฑ์ KPI2 เดิม (P ไม่เกิน 3 ได้ 3, เกิน 3 ถึง 5 ได้ 2, เกิน 5 ได้ 1) ต่างแค่งาน P = -100 ที่เป็น No Data

```dax
KPI2_FINAL =
VAR LevelNo = 'RENEW CONTRACT TASK'[KPI2_FINAL_LEVEL_SORT]
RETURN
    SWITCH (
        TRUE (),
        LevelNo = 99, 0,
        LevelNo <= 6, 3,
        LevelNo = 7, 2,
        1
    )
```

ข้อควรรู้ของแบบนี้: กล่องขวามีระดับที่ได้คะแนนต่างกัน (▲ ≤5% ได้ 2, ▲ ≤10% กับ ▲ >10% ได้ 1) และกล่องกลางได้ 3 เท่ากล่องซ้าย สีกล่องจึงเป็นสีตามตำแหน่ง ไม่ใช่สีตามคะแนน คลิกกล่องแล้วตัวเลขใหญ่เป็นค่าเฉลี่ยของระดับในกล่องนั้น
