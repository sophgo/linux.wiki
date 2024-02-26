Welcome to the Sophgo linux wiki!

**This wiki will collect activities related to Linux upstream for Sophgo products.**

If you want to add something on this wiki or find something wrong on this wiki, please contact: Chen Wang <unicorn_wang@outlook.com>.

# Upstream Status

Note: **"Patch Submitted Date"** and **"Link"** refer to the time when the latest patchset was submitted and the corresponding mailist link.

## Milk-V Duo family

| Component      | Patch Submitted Date | Status       | Link       | In mainline since version x |
|----------------|----------------------|--------------|------------|-----------------------------|
| Minimal        | Oct/6/2023           | Accepted     | [v2][d1]   | 6.7                         |
| GPIO           | Oct/19/2023          | Accepted     | [v4][d14]  | 6.8
| Clock          | Feb/13/2024          | Under Review | [v8][d2]   | N/A                         |
| Reset          | Nov/13/2023          | Under Review | [v1][d3]   | N/A                         |
| eFuse          | Nov/19/2023          | Under Review | [v1][d4]   | N/A                         |
| RTC            | Jan/22/2024          | Under Review | [v7][d5]   | N/A                         |
| Timer          | Jan/25/2024          | Under Review | [v2][d6]   | N/A                         |
| Watchdog       | Jan/25/2024          | Under Review | [v2][d7]   | N/A                         |
| PinCtrl        | Nov/13/2023          | Under Review | [v1][d8]   | N/A                         |
| SPI & I2C      | Feb/8/2024           | Under Review | [v2][d9]   | N/A                         |
| PWM            | Feb/23/2024          | Under Review | [v3][d10]  | N/A                         |
| SysCtrl        | Feb/14/2024          | Under Review | [v3][d11]  | N/A                         |
| MMC(driver)    | Feb/17/2024          | Under Review | [v1][d12]  | N/A                         |
| MMC(DTS)       | Feb/17/2024          | Under Review | [RFC][d13] | N/A                         |
| DMA            | Feb/20/2024          | Under Review | [v2][d15]  | N/A                         |

## Milk-V Pioneer (SG2042)

| Component      | Patch Submitted Date | Status       | Link      | In mainline since version x |
|----------------|----------------------|--------------|-----------|-----------------------------|
| Minimal        | Oct/7/2023           | Accepted     | [v5][p1]  | 6.7                         |
| Clock          | Feb/2/2024           | Under Review | [v10][p2] | N/A                         |
| Reset          | Jan/30/2024          | Under Review | [v3][p3]  | N/A                         |
| PinMux         | N/A                  | Not Started  |           | N/A                         |
| GPIO           | N/A                  | Not Started  |           | N/A                         |
| MMC            | N/A                  | Not Started  |           | N/A                         |
| I2C            | N/A                  | Not Started  |           | N/A                         |
| PWM            | N/A                  | Not Started  |           | N/A                         |
| MCU            | N/A                  | Not Started  |           | N/A                         |
| Thermal Control| N/A                  | Not Started  |           | N/A                         |
| MTD            | N/A                  | Not Started  |           | N/A                         |
| Network        | N/A                  | Not Started  |           | N/A                         |
| PCIe           | N/A                  | Not Started  |           | N/A                         |
| System Poweroff| N/A                  | Not Started  |           | N/A                         |


## Misc

| Component      | Patch Submitted Date | Status       | Link     | In mainline since version x |
|----------------|----------------------|--------------|----------|-----------------------------|
| N/A            | Oct/24/2023          | Under Review | [v1][m1] | 6.7                         |
| N/A            | Dec/4/2023           | Accepted     | [v5][m2] | 6.8                         |
| N/A            | Jan/30/2024          | Under Review | [v2][m3] | N/A                         |


[p1]:https://lore.kernel.org/linux-riscv/cover.1696663037.git.unicorn_wang@outlook.com/
[p2]:https://lore.kernel.org/linux-riscv/cover.1708223519.git.unicorn_wang@outlook.com/
[p3]:https://lore.kernel.org/linux-riscv/cover.1706577450.git.unicorn_wang@outlook.com/

[d1]:https://lore.kernel.org/linux-riscv/20231006121449.721-1-jszhang@kernel.org/
[d2]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953366482FEBFC5E7F6F34BBB4F2@IA1PR20MB4953.namprd20.prod.outlook.com/
[d3]:https://lore.kernel.org/linux-riscv/20231113005503.2423-1-jszhang@kernel.org/
[d4]:https://lore.kernel.org/linux-riscv/20231119131332.999-1-jszhang@kernel.org/
[d5]:https://lore.kernel.org/linux-riscv/20240122080500.2621-1-qiujingbao.dlmu@gmail.com/
[d6]:https://lore.kernel.org/linux-riscv/DM6PR20MB23167ABF18C1F004A5710D4FAB7A2@DM6PR20MB2316.namprd20.prod.outlook.com/
[d7]:https://lore.kernel.org/linux-riscv/DM6PR20MB2316366FC9ADCBC7B6E9C289AB7A2@DM6PR20MB2316.namprd20.prod.outlook.com/
[d8]:https://lore.kernel.org/linux-riscv/20231113005702.2467-1-jszhang@kernel.org/
[d9]:https://lore.kernel.org/linux-riscv/IA1PR20MB49539A9C5F5CFF6644ED2C2ABB442@IA1PR20MB4953.namprd20.prod.outlook.com/
[d10]:https://lore.kernel.org/linux-riscv/20240223082014.109385-1-qiujingbao.dlmu@gmail.com/
[d11]:https://lore.kernel.org/linux-riscv/PH7PR20MB4962F822A64CB127911978AABB4E2@PH7PR20MB4962.namprd20.prod.outlook.com/
[d12]:https://lore.kernel.org/linux-riscv/20240217144202.3808-1-jszhang@kernel.org/
[d13]:https://lore.kernel.org/linux-riscv/20240217144826.3944-1-jszhang@kernel.org/
[d14]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953C1E5F9EAA3699EA1D3DDBBD5A@IA1PR20MB4953.namprd20.prod.outlook.com/
[d15]:https://lore.kernel.org/lkml/PH7PR20MB49624AFE44E26F26490DC827BB502@PH7PR20MB4962.namprd20.prod.outlook.com/

[m1]:https://lore.kernel.org/linux-riscv/20231024-maternity-slang-fd3dcfb211c0@spud/
[m2]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953C912FC58C0D248976564BB86A@IA1PR20MB4953.namprd20.prod.outlook.com/
[m3]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953B158F6F575840F3D4267BB7D2@IA1PR20MB4953.namprd20.prod.outlook.com/