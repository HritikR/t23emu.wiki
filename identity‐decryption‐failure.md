# Identity Decryption Failure and Factory Validation Analysis

When I ran the original firmware in my emulator, execution halted during userspace startup. The supervisor daemon launched `ipc`, but `ipc` failed while attempting to read and decrypt the device identity, printing `[E][decrypt]Read and decrypt failed! retry times: 1`.

## How the Process Hierarchy Works

1. `daemon` is a small 8 KB watchdog wrapper. It forks and executes `ipc`, then monitors execution with `waitpid`. When `ipc` exits or crashes, `daemon` prints messages like `daemon Exit value=[-1]` or `Kill by signal=[4]`. The daemon binary itself does not contain any decryption or product validation logic; it simply reports the status of `ipc`.

2. `ipc` is the main 4.6 MB vendor application containing Tuya SDK integration, GV platform and factory logic, camera drivers, and media handling.

## Identity Decryption Mechanism

During factory provisioning, the camera's identity attributes (such as `product_key`, `uuid`, and `auth_key`) were saved into Tuya `simplekv` - `tuya_user.db`. These database values were encrypted using a key derived from the physical chip's unique 128-bit EFUSE Chip UID (`chipuid`).

When `ipc` boots, it imports `gv_decrypt_ininfo` and `gv_decrypt_exinfo` from `libgv_ipc.so`. That shared library reads raw data from `/dev/i2c-1` and calls `gv_decode_id_decrypt_buffer` inside `libgv_device_id_decryption.so`. Reverse engineering `libgv_device_id_decryption.so` revealed that the underlying cipher is AES 128-bit ECB (`aes128_ecb_decode`).

Each physical Ingenic T23 chip has its own unique 128-bit ID burned into EFUSE. Because my emulator's EFUSE model currently returns generic board information (`T23N`) rather than the specific 128-bit `chipuid` from the original hardware, `aes128_ecb_decode` cannot decrypt the payload correctly.

## Factory Product Map Validation (`gv_quick_factory_param_update`)

Once identity decryption completes, `ipc` performs a second validation step in `gv_quick_factory_param_update()` at address `0x00437378`.

It inspects the decrypted extended info payload at offset `gv_decrypt_exinfo() + 4` and compares it using `strcmp` against a hardcoded list of supported GV product IDs:

1. `qhjgaxmugu7yekm8`
2. `w9trdd1kvf1f44vb`
3. `2u9qofq7hcl10hyg`
4. `r6eugmx7f1gzeysw`
5. `gomab8hmgbbgzfj0`
6. `theukamgdf0mn3sw`
7. `omauiwilykbajyks`
8. `a7m2iyqenzgspyiw`
9. `rge8zmpws26uszva`
10. `pj5vh4ar7yjikuoc`
11. `zs0tx1fjtbgoaiqa`
12. `wqicvudkl16w12nz`
13. `agmptiiac9lm07ar`
14. `qvgnsde04d88gpbx`

If the string at `gv_decrypt_exinfo() + 4` does not match one of these supported IDs, `ipc` logs `factory profuct map not support` and exits with code `-1`.

## Dual Identity Requirements

I found that the application relies on two separate sets of identity metadata:

1. A GV Factory Product Map ID expected at `gv_decrypt_exinfo() + 4` for `ipc`'s factory check.
2. Tuya Identity Credentials expected by `tuya_ipc_init_sdk` and `simplekv_read`
