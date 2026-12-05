# Tinh tay 13 x 11, W=4

| cnt | mplier | mplier[0] | mcand     | acc truoc | acc sau   |
|-----|--------|-----------|-----------|-----------|-----------|
| 0   | 1011   | 1         | 0000 1101 | 0000 0000 | 0000 1101 |
| 1   | 0101   | 1         | 0001 1010 | 0000 1101 | 0010 0111 |
| 2   | 0010   | 0         | 0011 0100 | 0010 0111 | 0010 0111 |
| 3   | 0001   | 1         | 0110 1000 | 0010 0111 | 1000 1111 |

Ket qua p = 143

- mcand phai rong 2W = 8 bit (thay vi 4 bit) vi moi chu ky mcand dich trai 1 bit (den cnt=3 da dich sang bit thu 7), neu chi co 4 bit se bi tran va mat du lieu khi cong vao acc.
- cnt chay tu 0 den 3 can 2 bit; voi W = 16 (chay tu 0 den 15) can 4 bit.
