# SignalDesk Workflow Health & Blind Spot Detector

**Track A: Fictional Domain Packet**

**What I built:** 
A lightweight Python script that serves as a  health check for the SignalDesk workflows. It performs a basic data quality scan, calculates success rates based on completed runs, and specifically flags "Blind Spots"—instances where the model is highly confident but humans are rejecting the output.

**Who it is for:** 
The SignalDesk product team, to help them quickly identify which workflows are succeeding and where model confidence is misleading them. 

**Data & Assumptions:** 
Used `product_usage_events.csv` provided by SignalDesk team. I assumed that `accepted_output` meant that the output was mostly correct. I intentionally ignored `avg_minutes_saved` as the prompt noted it was highly estimated. I also assumed that `flagged_for_review` was mostly a indicator of output quality or of the quality of the flagging system itself.  

**Issues noticed:** 
1. **Missing data:** There are logging errors causing missing confidence scores (e.g., Row 30 notes "confidence missing as text"). 
2. **Exepction catching:** catching exceptions in data proved to be somewhat difficult due to the abstract nature of exceptions.

**Next steps:** 
Investigate the "Reply draft" review policy change to see why it caused a spike in rejections. Long-term, I would automate this script to run weekly and alert the team whenever a high-confidence/low-acceptance blind spot occurs. I would also expand the list of exepctions caught by the system inorder to prevent any technical issues from being slipping under our teams sight. 

**total time**
In total this project took me about 46 minutes to fully complete the code and the report 