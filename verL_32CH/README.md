# verL_32CH：32 通道應變規佈線版本

開啟 [QuarterBridge_verL_32CH.PrjPcb](QuarterBridge_verL_32CH.PrjPcb)。專案包含四張原理圖、自有元件庫與 [QuarterBridge32-ConnectorR.PcbDoc](QuarterBridge32-ConnectorR.PcbDoc)。J1／J2 對應 CH1–CH16，J3／J4 對應 CH17–CH32。[302 腳接線表](connector-pinout.csv)涵蓋四個接頭。

- PCB 為 133.0 × 65.1 mm，含六個 Ø2.7 mm 板固定孔。中央上下兩孔由兩組通道共用。
- 四組獨立 AGND 各服務八通道，各有一組 R∥C∥TVS 接至共用機殼地。上方 B、C 保護元件已對稱內移，局部接地走線已導圓。
- J1↔J2 與 J3↔J4 的 128 條訊號網路新增 360 個原生相切圓弧。340 處 R=0.50 mm，12 處 R≈0.195 mm，8 處 R≈0.390 mm。保留原有 512 個訊號圓弧、長直線及零訊號過孔。

## 驗證狀態

32 通道原理圖已在 Altium 編譯，原生 ERC 為 0。最後的圓角修改已在 Altium 編輯器中執行原生 DRC，只剩四組 AGND 未連線共 134 處（A 34、B 33、C 35、D 32），其他已啟用規則皆為 0。

當時授權擋住原 PCB 覆存及重新開檔。專案引用的圓角 PCB 由已驗證的走線與圓弧資料獨立寫出，已核對 Altium 檔內的資料與 SHA-256，尚未在 Altium 重新開啟該檔驗證。仍有 AGND 布線與實際螺絲、墊片、機殼干涉確認待完成。[驗證摘要](verification.json)
