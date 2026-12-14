# CS:APP Bomb Lab

204437 ความปลอดภัยระบบคอมพิวเตอร์

วิเคราะห์ด้วย `objdump -d bomb` และ GDB 17.1 (Linux x86-64) ใน GDB ตั้ง `break explode_bomb` ไว้ก่อนทุกครั้ง เก็บคำตอบใน `answers.txt` บรรทัดละด่าน

## Phase 1

โปรแกรมส่ง `$0x402400` เข้า `strings_not_equal` เพื่อเทียบกับข้อความที่พิมพ์ ถ้าไม่เท่ากันจะระเบิด

```text
(gdb) break *0x400ee9
(gdb) run answers.txt
(gdb) x/s $rsi
0x402400:  "Border relations with Canada have never been better."
```

`$rsi` คืออาร์กิวเมนต์ตัวที่สอง จึงเป็นสตริงเป้าหมาย

คำตอบ: `Border relations with Canada have never been better.`
ผลทดสอบ: ผ่าน ส่วน `hello` ระเบิด

## Phase 2

`read_six_numbers` อ่านเลข 6 ตัวลงสแตก ตัวแรกต้องเป็น 1 (`cmpl $0x1,(%rsp)`) จากนั้นลูปเอาตัวก่อนหน้ามา `add %eax,%eax` (คูณ 2) แล้วเทียบกับตัวปัจจุบัน

```text
(gdb) break *0x400f0a
(gdb) run answers.txt
(gdb) x/6dw $rsp
0x7fffffffcee0:  1   2   4   8
0x7fffffffcef0:  16  32
```

คำสั่งนี้ยืนยันว่าเลขที่ป้อนเรียงอยู่บนสแตกตามลำดับ

คำตอบ: `1 2 4 8 16 32`
ผลทดสอบ: ผ่าน

## Phase 3

อ่าน `"%d %d"` ตัวแรก `a` ต้องอยู่ใน 0 ถึง 7 แล้ว `jmp *0x402470(,%rax,8)` กระโดดตาม jump table แต่ละ case ใส่ค่าคงที่ใน `%eax` ซึ่งต้องเท่ากับตัวที่สอง

```text
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
(gdb) break *0x400fbe
(gdb) run answers.txt
(gdb) p $eax
$1 = 207
```

ช่องแรกของตารางชี้ไป `0x400f7c` ซึ่งคือ `mov $0xcf,%eax` (207) เมื่อเทียบทุกช่องแบบเดียวกันได้คู่ `0 207`, `1 311`, `2 707`, `3 256`, `4 389`, `5 206`, `6 682`, `7 327`

คำตอบ: `0 207`
ผลทดสอบ: ผ่านทั้ง 8 คู่

## Phase 4

อ่านเลข `x y` โดยต้องมี `x <= 14`, `func4(x, 0, 14) == 0` และ `y == 0` ฟังก์ชัน `func4` เป็น binary search ที่เรียกตัวเอง

```c
int func4(int x, int low, int high) {
    int mid = low + (high - low) / 2;
    if (mid > x) return 2 * func4(x, low, mid - 1);
    if (mid < x) return 2 * func4(x, mid + 1, high) + 1;
    return 0;
}
```

ผลเป็น 0 เมื่อไม่เคยค้นไปทางขวา ค่า `mid` ทางซ้ายคือ 7, 3, 1, 0

```text
(gdb) break func4
(gdb) break *0x40104d
(gdb) run answers.txt
(gdb) p $edi
$1 = 7
(gdb) p $edx
$3 = 14
(gdb) continue
(gdb) p $eax
$4 = 0
```

`x = 7` ตรงกับ `mid` รอบแรก จึงคืน 0 ทันที

คำตอบ: `7 0`
ผลทดสอบ: ลอง x = 0 ถึง 14 ผ่านเฉพาะ 0, 1, 3, 7

## Phase 5

ต้องพิมพ์ 6 ตัวอักษร โปรแกรมเอา 4 บิตล่างของแต่ละตัว (`and $0xf`) เป็น index เปิดตารางที่ `0x4024b0` ผลที่ได้ต้องตรงกับสตริงที่ `0x40245e`

```text
(gdb) x/s 0x40245e
0x40245e:  "flyers"
(gdb) x/16c 0x4024b0
0x4024b0:  109 'm'  97 'a'  100 'd'  117 'u'  105 'i'  101 'e'  114 'r'  115 's'
0x4024b8:  110 'n'  102 'f'  111 'o'  116 't'  118 'v'  98 'b'  121 'y'  108 'l'
(gdb) break *0x4010bd
(gdb) run answers.txt
(gdb) x/s $rdi
0x7fffffffcf00:  "flyers"
```

ตัวอักษรของ `flyers` อยู่ที่ index 9, 15, 14, 5, 6, 7 อักขระที่มี 4 บิตล่างตามนี้คือ `i o n e f g`

คำตอบ: `ionefg`
ผลทดสอบ: ผ่าน

## Phase 6

อ่านเลข 6 ตัว ต้องเป็น 1 ถึง 6 ไม่ซ้ำกัน แปลงแต่ละตัวเป็น `7 - x` แล้วเรียง linked list ใหม่ตามลำดับนั้น ค่าในลิสต์ต้องเรียงจากมากไปน้อย (`jge`)

```text
(gdb) x/24dw 0x6032d0
0x6032d0 <node1>:  332  1  6304480  0
0x6032e0 <node2>:  168  2  6304496  0
0x6032f0 <node3>:  924  3  6304512  0
0x603300 <node4>:  691  4  6304528  0
0x603310 <node5>:  477  5  6304544  0
0x603320 <node6>:  443  6  0        0
```

เรียงจากมากไปน้อยได้โหนด `3 4 5 6 1 2` ย้อน `7 - x` ได้ `4 3 2 1 6 5`

```text
(gdb) break *0x40116f
(gdb) run answers.txt
(gdb) x/6dw $rsp
0x7fffffffcea0:  3  4  5  6
0x7fffffffceb0:  1  2
```

ค่าบนสแตกหลังแปลงตรงกับลำดับโหนดที่ต้องการ

คำตอบ: `4 3 2 1 6 5`
ผลทดสอบ: ผ่าน

## ผลรวม

รัน `./bomb answers.txt` บน GitHub Codespaces ผ่านครบ 6 ด่าน

```text
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```
