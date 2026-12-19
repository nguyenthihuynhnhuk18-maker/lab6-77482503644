# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyenthihuynhnhu  MSSV: 77482503644

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua:Latch inferred for signal tong.
- Dong RTL sai va cach sua:Doi if (mplier[0]) tong = acc + mcand; thanh tong = acc + mcand;
- Vi sao smoke test va tb_mul16 van PASS voi ban loi:Tong chi duoc su dung khi mplier[0] = 1.
- Sau khi sua - tong so cell (Number of cells):364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...):87 / 0

## Buoc 3 - Chay flow

- Ten thu muc run:RUN_2026-12-19_08-48-57
- Thoi gian chay (phut):2.02
- Flow ket thuc voi dong nao:Flow complete.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735|
| Dien tich cell (um^2) | 5793.06|
| Dien tich die (um^2) | 14202.6|
| Setup worst slack (ns) | 13.2830|
| Hold worst slack (ns) | 0.1033|
| So vi pham setup / hold | 0 / 0|

Thu chu ky ngan (CLOCK_PERIOD = 3 ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | -2.7164|
| So vi pham setup | 256|
| Goc PVT xau nhat (setup) | max_ss_100C_1v60|
- So cell tang tu 735 len 840 (14.3%).
- Dien tich cell tang tu 5793.06 len 7100.56 um^2 (22.6%).
- Flow tang dien tich de cai thien timing, nhung setup slack van am.
- Tan so toi da uoc luong (MHz):148.9

## Buoc 5 - Layout

- Kich thuoc die (um x um):113.935 x 124.655
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:Day kim loai chay ngang va doc. Cac chan I/O nam doc bien die.

## Buoc 6 - DRC va LVS

- So loi DRC Magic:0
- So loi DRC KLayout:0
- Dong ket luan cua Netgen LVS:Circuits match uniquely.
- So vi pham antenna:0
