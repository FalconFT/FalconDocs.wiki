Inside package Generate DW movements:

SELECT * FROM [accounting].[GetMovementsExtendedInfoForDW]() where movementid = 0

Where movementId is the duplicated movement from error log:

<img width="686" height="192" alt="image" src="https://github.com/user-attachments/assets/ae802b59-ba2a-47b4-95bb-d0d23c246854" />

Error log can be found in OLD Sql Server Management studio (19, not in 22 at this moment)

<img width="708" height="418" alt="image" src="https://github.com/user-attachments/assets/254b7be9-5594-4635-b96c-29718b1d6097" />
