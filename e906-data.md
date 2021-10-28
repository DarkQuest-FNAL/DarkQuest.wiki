Taken from: [https://cdcvs.fnal.gov/redmine/projects/seaquest-production/wiki](CDCVS wiki).

Runs:
| Run |	Description
| ----------- | ----------- |
| Run 2	| Trigger road sets: #57 and #59. Run range: 8910 - 10912.|
| Run 3	|Trigger road sets: #62 - #70. Run range: 11272 - 16077. Magnet polarity flip between runs 12494 and 12495. Run 12501 is the first physics run with the changed magnet polarity.|
| Run 4	| The former half of the data taking in FY 2016, with D1 = the Colorado chamber.|
| Run 5	| The latter half of the data taking in FY 2016, with D0 = the LANL chamber as well as D1.|
| Run 2017 | FY 2017, the last data taking of E906. | 

Data production per dataset:

| Dataset| Production| Good-Run List| Note| 
| ------ | --------- | ----------- | ----------- | 
| Roadset 57 | R008 | /data2/production/list/R008/R008_roadset_57.list | The event-level info (i.e. "Run", "Event", etc.) is stored in R007 schema. |
| Roadset 59 | R008 | /data2/production/list/R008/R008_roadset_59.list | The event-level info (i.e. "Run", "Event", etc.) is stored in R007 schema.| 
| Roadset 62 | R008 | /data2/production/list/R008/R008_roadset_62.list | The event-level info (i.e. "Run", "Event", etc.) is stored in R007 schema.|
| Roadset 67 | R008 | /data2/production/list/R008/R008_roadset_67.list | The event-level info (i.e. "Run", "Event", etc.) is stored in R007 schema.| 
| Roadset 70 | R008 | /data2/production/list/R008/R008_roadset_70.list | The event-level info (i.e. "Run", "Event", etc.) is stored in R007 schema. |
| Run 5ea | 008|/data2/production/list/R008/R008_roadset_78_run5ea.list | The event-level info (i.e. "Run", "Event", etc.) is stored in R007 schema. |
| Run 5eb | R008 | /data2/production/list/R008/R008_roadset_78_run5eb.list | n/a |
| Run 2017 | R009 | /data2/production/list/R009/R009_fy2017.list | n/a |

Trigger description:
* NIM1: `Both Top and Bottom hodoscopes in all stations fired`
* NIM2: `Both Right and Left hodoscopes in all stations fired`
* FPGA1: `Top-Bottom || Bottom-Top (mu+ & mu- )`
* FPGA2: `Top-Top || Bottom-Bottom (mu+ & mu-)`
* FPGA3: `Top-Top || Bottom-Bottom (mu+ OR mu-)`
* FPGA4: `Top || Bottom (mu+ OR mu-)`
* FPGA5: `nHiPxPlusTop > 0 || nHiPxMinusTop > 0 || nHiPxPlusBot > 0 || nHiPxMinusBot > 0, Px>3.0 GeV`