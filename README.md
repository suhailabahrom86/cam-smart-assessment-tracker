# CAM Smart Assessment Tracker v30

## Main Fix

Bulk Edit now updates the working dataframe immediately after paste.

### Fixed
- Bulk Edit marks affect calculation immediately after paste.
- Save button stores the latest Bulk Edit values correctly.
- At Risk detection uses latest Bulk Edit marks.
- Blank cells remain blank.
- Matric No and Name remain locked.
- Decimal marks are rounded to integer after paste.
- Marks are clipped to the correct maximum:
  - TS1-TS6: 5
  - Q1-Q3: 20
  - OBT1-OBT3: 15

## Run

```bash
pip install -r requirements.txt
streamlit run app.py
```
