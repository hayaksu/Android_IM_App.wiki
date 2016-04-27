
The detection process is based on Textmining approach:


**Text Manipulation**
- Collect real spam messages from IM.
- Remove ignore words.
- Normalize and stem.
- Index words saved on Parse DB.

**Data Mining technique**
- Use Apriori Algorithm to infer Association Rules.
- Save the association rules (text patterns) in Parse DB.


**The following figures illustrates Application architecture in both training and testing phases**


[[https://github.com/hayaksu/Android_IM_App/blob/master/wiki-figures/training.png]]

[[https://github.com/hayaksu/Android_IM_App/blob/master/wiki-figures/testing.png]]
