# verL：R 圓角走線版本

開啟 [QuarterBridge_verL_45deg.PrjPcb](QuarterBridge_verL_45deg.PrjPcb)。本版本由 verL 複製後獨立調整，保留自己的原理圖、PCB 與元件庫；clone 後可直接開啟，不需要 MCP。檔名中的 `45deg` 沿用最初試作名稱，目前下半部轉角已改為 R 圓角。

## 目前設計（2026-12-14）

- J1：51 pin BR Micro-D；J2：100 pin CBR Micro-D。接頭腳位沿用 verL。
- 電阻至 J2 的 64 條訊號路徑，先整理長直線、45° 轉折與繞孔等距，再將 256 個轉角改為與直線相切的 R=0.50 mm 原生圓弧，線寬維持 0.20 mm。
- CH1–CH8 與 CH9–CH16 的訊號路徑以 X=35 mm 左右鏡像；單數通道 Top、雙數 Bottom，訊號 VIA 為 0。
- CCH_A1／CCH_B1 移至 TVS_A／TVS_B 下方：中心 X=5／65 mm、Y=11.75 mm，維持原朝向。重接相關 AGND／CHASSIS_GND 走線，保留既有 2 mm 機殼地間距，並調整 TVS_B 絲印位置。
- 其餘元件及焊墊位置、訊號連接、J1 上方走線、規則、板框、地銅與 42 個 CHASSIS_GND VIA 保留。全板為 985 段直線、256 個圓弧。

## 驗證

Altium 原生 DRC 維持 66 項既有 AGND 未連線（AGND_A 34、AGND_B 32）；其餘本次已啟用的間距、短路、線寬、孔間距、防焊、絲印及 Net Antennae 等規則為 0。回讀確認 64 條訊號網路連通。原理圖未因本次佈局修改而變更，本次未重新執行 ERC。仍為開發版本，AGND 尚待完成。

- [電容移位前後](../docs/verL_45deg/CCH-before-after.png)
- [目前上下層全板走線](../docs/verL_45deg/verL-Top-Bottom.png)
- [Altium DRC 報告](../docs/verL_45deg/native-drc.html)／[規則摘要](../docs/verL_45deg/native-drc.json)
- [回讀驗證](../docs/verL_45deg/final-verification.json)
- [J1／J2 線束腳位表](connector-harness-pinout.csv)／[J2 通道腳位表](J2-channel-pinout.csv)

保留整個版本資料夾；專案引用同資料夾內的相對檔名，3D 模型已內嵌於 PCB／PcbLib。使用本資料夾的元件庫更新元件。歷史備份、Reports 中間資料與本機環境不納入 Git。
