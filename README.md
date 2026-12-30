# 컴퓨터구조 과제 2: 단일 사이클 데이터패스

MIPS 명령어 3개를 기계어로 바꿔 `memfile.dat`에 넣고, 단일 사이클 데이터패스에서 시뮬레이션했다.

| 명령어 | 기계어 | 결과 |
|---|---|---|
| `addi $t0, $zero, 7` | `20080007` | `$t0 = 7` |
| `addi $t1, $zero, 3` | `20090003` | `$t1 = 3` |
| `sub $t2, $t0, $t1` | `01095022` | `$t2 = 4` |

레지스터 번호는 `$t0 = 8`, `$t1 = 9`, `$t2 = 10`이다.

## 실행

Icarus Verilog와 GNU Make가 필요하다.

```sh
make
```

## 결과

```text
PC: 00000000 | Result:          7 (Expected 7)
PC: 00000004 | Result:          3 (Expected 3)
PC: 00000008 | Result:          4 (Expected 4)
```
