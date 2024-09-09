Welcome to the Sophgo linux wiki!

**This wiki will collect activities related to Linux upstream for Sophgo products.**

If you want to add something on this wiki or find something wrong on this wiki, please contact: Chen Wang <unicorn_wang@outlook.com>.

# Upstream Status

Notes: 

- **"Patch Submitted Date"** and **"Link"** refer to the time when the latest patchset was submitted and the corresponding mailist link.
- If the **"Comments"** column is marked as "Inactive", it means that the patch submitter is no longer active and hopes that someone new will take over. If you wish to take over, please contact the original author privately to ensure that there are no conflicts and a smooth handover. Please contact us (Chen Wang <unicorn_wang@outlook.com>) after confirmation of handover to update the content of "Comments" column.

**Last updated: Sep/06/2024**

## [Milk-V Duo family](https://milkv.io/duo)

| Component      | Patch Submitted Date | Status       | Link       | In mainline since version x | Comments |
|----------------|----------------------|--------------|------------|-----------------------------|----------|
| Minimal        | Oct/06/2023          | **Accepted** | [v2][d1]   | 6.7                         |          |
| GPIO           | Oct/19/2023          | **Accepted** | [v4][d14]  | 6.8                         |          |
| Clock          | Mar/09/2024          | **Accepted** | [v9][d2]   | 6.10                        |          |
| Reset          | Nov/13/2023          | Under Review | [v1][d3]   | N/A                         | Inactive |
| eFuse          | Nov/19/2023          | Under Review | [v1][d4]   | N/A                         | Inactive |
| RTC            | Apr/28/2024          | Under Review | [v9][d5]   | N/A                         | Inactive |
| Timer          | Jan/25/2024          | Under Review | [v2][d6]   | N/A                         | Inochi   |
| Watchdog       | Jan/25/2024          | Under Review | [v2][d7]   | N/A                         | Inochi   |
| PinCtrl        | Aug/02/2024          | **Accepted** | [v4][d8]   | Applied to linux-pinctrl/for-next and sophgo/for-next，expected to be picked in 6.12 |          |
| SPI & I2C      | Feb/08/2024          | **Accepted** | [v2][d9]   | 6.10                        |          |
| PWM            | May/01/2024          | Under Review | [v7][d10]  | N/A                         | Inactive |
| SysCtrl        | Feb/14/2024          | Under Review | [v3][d11]  | N/A                         | Inochi   |
| SDHCI (driver) | Feb/17/2024          | **Accepted** | [v1][d12]  | 6.9                         |          |
| SDHCI (DTS)    | Feb/17/2024          | **Accepted** | [RFC][d13] | 6.10                        |          |
| DMA-MUX        | Sep/02/2024          | Under Review | [v13][d15] | N/A                         | Inochi   |
| DMA            | Apr/12/2024          | **Accepted** | [v1][d17]  | Applied to sophgo/for-next，expected to be picked in 6.12 |          |
| USB            | Mar/26/2024          | **Accepted** | [v1][d16]  | 6.10                        | Inochi   |
| USB phy        | May/05/2024          | Under Review | [v3][d18]  | N/A                         | Inochi   |
| SPI Nor        | Apr/27/2024          | Under Review | [v1][d20]  | N/A                         | Inactive |
| Thermal        | Jul/16/2024          | Under Review | [v4][d21]  | N/A                         | Haylen Chu |
| Mailbox        | Jul/15/2024          | Under Review | [v2][d23]  | N/A                         | Inactive |
| SARADC         | Aug/29/2024          | Under Review | [v5][d24]  | N/A                         | Thomas Bonnefille |
| DRM            | N/A                  | Not Started  | -          | N/A                         |          |
| Media          | N/A                  | Not Started  | -          | N/A                         |          |
| TPU            | N/A                  | Not Started  | -          | N/A                         |          |
| Remote-proc    | N/A                  | Not Started  | -          | N/A                         |          |
| ETH            | N/A                  | Not Started  | -          | N/A                         |          |

## [Milk-V Pioneer (SG2042)](https://milkv.io/docs/pioneer/overview)

| Component      | Patch Submitted Date | Status       | Link      | In mainline since version x |Comments |
|----------------|----------------------|--------------|-----------|-----------------------------|---------|
| Minimal        | Oct/07/2023          | **Accepted** | [v5][p1]  | 6.7                         |         |
| Clock          | Jun/06/2024          | **Accepted** | [v16][p2] | 6.11                        |         |
| Reset          | Jan/30/2024          | **Accepted** | [v3][p3]  | 6.9                         |         |
| PinMux         | N/A                  | Not Started  |           | N/A                         | Inochi  |
| GPIO           | Aug/19/2024          | **Accepted** | [v1][p7]  | Applied to sophgo/for-next，expected to be picked in 6.12 |         |
| SDHCI           | Aug/05/2024          | **Accepted** | [v6][p5]  | Applied to mmc/next & sophgo/for-next，expected to be picked in 6.12 |         |
| I2C            | Jul/29/2024          | **Accepted** | [v2][p6]  | Applied to sophgo/for-next，expected to be picked in 6.12 |         |
| PWM            | Sep/05/2024          | Under Review | [v1][p8]  | N/A                         | Chen    |
| HWMON MCU      | Aug/17/2024          | **Accepted** | [v11][p4] | Applied to linux-staging/hwmon-next & sophgo/for-next，expected to be picked in 6.12 |         |
| Thermal Control| N/A                  | Under Dev~   |           | N/A                         | Chen    |
| MTD            | N/A                  | Not Started  |           | N/A                         |         |
| Network        | N/A                  | Not Started  |           | N/A                         |         |
| PCIe           | N/A                  | Not Started  |           | N/A                         |         |
| Key Poweroff   | N/A                  | Under Dev~   |           | N/A                         | Chen    |

## [Duo-S](https://milkv.io/docs/duo/getting-started/duos)

| Component      | Patch Submitted Date | Status       | Link     | In mainline since version x | Comments |
|----------------|----------------------|--------------|----------|-----------------------------|----------|
| Minimal        | Apr/21/2024          | Under Review | [v6][d19]| N/A                         | Inactive |

## [Huashan Pi](https://en.sophgo.com/product/introduce/huashan.html)

| Component      | Patch Submitted Date | Status       | Link     | In mainline since version x | Comments |
|----------------|----------------------|--------------|----------|-----------------------------|----------|
| Minimal        | Oct/19/2023          | **Accepted** | [v4][h1] | 6.8                         |          |
| SDHCI          | Jul/23/2024          | **Accepted** | [v1][h2] | Applied to sophgo/for-next，expected to be picked in 6.12 |          |

## [LicheeRV Nano](https://wiki.sipeed.com/hardware/zh/lichee/RV_Nano/1_intro.html)

| Component      | Patch Submitted Date | Status       | Link     | In mainline since version x | Comments |
|----------------|----------------------|--------------|----------|-----------------------------|----------|
| Minimal        | Jul/11/2024          | **Accepted** | [v4][l1] | Bindings part is expected to be picked in 6.12, DTS part needs rework |          |


[p1]:https://lore.kernel.org/linux-riscv/cover.1696663037.git.unicorn_wang@outlook.com/
[p2]:https://lore.kernel.org/linux-riscv/cover.1717661798.git.unicorn_wang@outlook.com/
[p3]:https://lore.kernel.org/linux-riscv/cover.1706577450.git.unicorn_wang@outlook.com/
[p4]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953DF0AE7210A6D74162952BB822@IA1PR20MB4953.namprd20.prod.outlook.com/
[p5]:https://lore.kernel.org/linux-riscv/cover.1722847198.git.unicorn_wang@outlook.com/
[p6]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953DB82FB7D75BF8409FFF4BBB72@IA1PR20MB4953.namprd20.prod.outlook.com/
[p7]:https://lore.kernel.org/linux-riscv/20240819080851.1954691-1-unicornxw@gmail.com/
[p8]:https://lore.kernel.org/linux-riscv/cover.1725536870.git.unicorn_wang@outlook.com/

[d1]:https://lore.kernel.org/linux-riscv/20231006121449.721-1-jszhang@kernel.org/
[d2]:https://lore.kernel.org/lkml/IA1PR20MB4953512A4DCAF293D7B1CBC2BB262@IA1PR20MB4953.namprd20.prod.outlook.com/
[d3]:https://lore.kernel.org/linux-riscv/20231113005503.2423-1-jszhang@kernel.org/
[d4]:https://lore.kernel.org/linux-riscv/20231119131332.999-1-jszhang@kernel.org/
[d5]:https://lore.kernel.org/linux-riscv/20240428060848.706573-1-qiujingbao.dlmu@gmail.com/
[d6]:https://lore.kernel.org/linux-riscv/DM6PR20MB23167ABF18C1F004A5710D4FAB7A2@DM6PR20MB2316.namprd20.prod.outlook.com/
[d7]:https://lore.kernel.org/linux-riscv/DM6PR20MB2316366FC9ADCBC7B6E9C289AB7A2@DM6PR20MB2316.namprd20.prod.outlook.com/
[d8]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953DC78BB0FE0C57EA94F91BBB32@IA1PR20MB4953.namprd20.prod.outlook.com/
[d9]:https://lore.kernel.org/linux-riscv/IA1PR20MB49539A9C5F5CFF6644ED2C2ABB442@IA1PR20MB4953.namprd20.prod.outlook.com/
[d10]:https://lore.kernel.org/linux-pwm/20240501083242.773305-1-qiujingbao.dlmu@gmail.com/
[d11]:https://lore.kernel.org/linux-riscv/PH7PR20MB4962F822A64CB127911978AABB4E2@PH7PR20MB4962.namprd20.prod.outlook.com/
[d12]:https://lore.kernel.org/linux-riscv/20240217144202.3808-1-jszhang@kernel.org/
[d13]:https://lore.kernel.org/linux-riscv/20240217144826.3944-1-jszhang@kernel.org/
[d14]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953C1E5F9EAA3699EA1D3DDBBD5A@IA1PR20MB4953.namprd20.prod.outlook.com/
[d15]:https://lore.kernel.org/linux-riscv/IA1PR20MB49539E5AB43E44E9DE5473F1BB922@IA1PR20MB4953.namprd20.prod.outlook.com/
[d16]:https://lore.kernel.org/linux-riscv/IA1PR20MB49537ED844CEBF19880326CEBB352@IA1PR20MB4953.namprd20.prod.outlook.com/
[d17]:https://lore.kernel.org/lkml/IA1PR20MB4953BD73E12B8A1CDBD9E1A3BB042@IA1PR20MB4953.namprd20.prod.outlook.com/
[d18]:https://lore.kernel.org/linux-riscv/IA1PR20MB4953C1876484E149AA390DD5BB1D2@IA1PR20MB4953.namprd20.prod.outlook.com/
[d19]:https://lore.kernel.org/linux-riscv/20240421055710.143617-1-michael.opdenacker@bootlin.com/
[d20]:https://lore.kernel.org/linux-riscv/20240427075426.662671-1-qiujingbao.dlmu@gmail.com/
[d21]:https://lore.kernel.org/linux-riscv/SEYPR01MB422158B2766DA03728AD90CBD7A22@SEYPR01MB4221.apcprd01.prod.exchangelabs.com/
[d23]:https://lore.kernel.org/linux-riscv/SYBP282MB223825D5903777B937A8A377C4A02@SYBP282MB2238.AUSP282.PROD.OUTLOOK.COM/
[d24]:https://lore.kernel.org/linux-riscv/20240829-sg2002-adc-v5-0-aacb381e869b@bootlin.com/

[h1]:https://lore.kernel.org/linux-riscv/IA1PR20MB495399CAF2EEECC206ADA7ABBBD5A@IA1PR20MB4953.namprd20.prod.outlook.com/
[h2]:https://lore.kernel.org/linux-riscv/IA1PR20MB49538AC83C5DB314D10F7186BBA92@IA1PR20MB4953.namprd20.prod.outlook.com/

[l1]:https://lore.kernel.org/linux-riscv/20240711-sg2002-v4-0-d97ec2367095@bootlin.com/
