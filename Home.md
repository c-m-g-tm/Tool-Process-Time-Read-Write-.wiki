Welcome to the Tool-Process-Time-Read-Write- wiki!

![ToolDataLesenSchreibenSchrittStart](https://github.com/user-attachments/assets/7a396cd7-4be9-4b6a-9e09-af8709709f6c)


Beispiel File mpf:
-------------------------------------------------------------

;%_N_00079502-A_085_FRAESTEIL_UN12_1_aw_MPF
N100 G64
N110  ; Definition des Rohteils
N120  WRTPR("Block(-55.,-13.,265.503,55.,47.,225.503)")
N130 CYCLE832 (0.05,_SEMIFIN, 1)
N140 
N150 G0 G511
N160  T="MK-D50-ALU-ECK"
N170  M6
N180  S4000  F2700 M03
N190  T="SSF_D12_ALU"

-------------------------------------------------------------
Tool Read - Alle Werkzeug Daten werden ausgelesen
-------------------------------------------------------------

N160  T="MK-D50-ALU-ECK"
N190  T="SSF_D12_ALU"
N450  T="SSF_D12_ALU"
N490  T="B-D5.6-HPC-K„

--------------------------------------------------------------
Del Nxxx  -  Zeilennummerierung wird entfernt
--------------------------------------------------------------

"MK-D50-ALU-ECK"
"SSF_D12_ALU"
"SSF_D12_ALU"
"B-D5.6-HPC-K"

--------------------------------------------------------------
Del Dublicat - Alle  mehrmals vorhanden Tools werden glöscht
--------------------------------------------------------------

"MK-D50-ALU-ECK"
"SSF_D12_ALU"
"B-D5.6-HPC-K"
"NC-AN-D12-VHM"


--------------------------------------------------------------
TProcess  - letzter Schritt ist das erzeugen des Tool_Process_Time
--------------------------------------------------------------

;#TOOL_PROCESS_TIME["MK-D50-ALU-ECK"]=00:02:00#
;#TOOL_PROCESS_TIME["SSF_D12_ALU"]=00:02:00#
;#TOOL_PROCESS_TIME["B-D5.6-HPC-K"]=00:02:00#
;#TOOL_PROCESS_TIME["NC-AN-D12-VHM"]=00:02:00#


--------------------------------------------------------------
Zum Schluss muss alles in der Kopfzeile mpf hinzugefügt werden
sonst kann keine Standzeiten im JMS PL ermittelt werden.
--------------------------------------------------------------

;%_N_5058980-000_aw_MPF
;#PRODUCT=Produktname - S1#
;#DESCRIPTION=S1 Erste Seite#
;#WORKPIECE_OVERSIZE_LEFT=1#
;#WORKPIECE_OVERSIZE_RIGHT=1#
;#WORKPIECE_OVERSIZE_TOP=1#
;#PROCESS_TIME=10:00:00#;
;#TOOL_PROCESS_TIME["SSF_D12_ALU"]=00:02:00#
N100 G64


Link zum Artikel:  [Tool Process Time](https://www.linkedin.com/posts/thomas-meier-c-m-g_werkzeugdaten-aus-nc-mpf-file-lesen-rausschreiben-activity-7312144729763127297-7Lpe?utm_source=share&utm_medium=member_desktop&rcm=ACoAABSR2igBm8yl_mLZ5eISVKDJ-Qq-g1JABN4)




