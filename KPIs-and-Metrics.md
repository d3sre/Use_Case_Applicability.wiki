The goal of the taxonomy is to create meaningful numbers, actually reflecting the challenges a SOC faces and assisting with illustrating these problems to management.

# Metrics
These metrics were first time presented at HACK.LU 2019. The main goal is to create metrics that reflect quality and can be influenced by the SOC.

KPI | Explanation | Target Value 
 :-------------------------- |:----------------------------------------------------| :-----:
 Number of Log Management Rule Configuration Error events per month | This value reflects the rules configured in the SIEM by the SOC Analysts. A high number suspects bad quality of rules, more training or experience needed. | < 10 % 
 Number of Announced Administrative/User Action events per month | This value reflects suppressions that should be improved. | < 10 % 
 Number of Bad IOC/rule pattern value events per month | If too many events were created by bad IOCs or rule pattern values, the source or the trust in it should be questioned. | < 5 % 
 Number of Confirmed Attack attempt without IR actions (best matched with Log Source Category) | Number of events detected but prevented by measures in place or where the alert isn’t viewed as a high risk. | > 50 % 
 Number of Confirmed Attack attempt with IR actions (best matched with Log Source Category) | Very high numbers → Security Architecture should be updated <br> Very low numbers → The rules aren‘t detecting or you are safe | :) 



# Heatmaps
The heatmaps are supposed to illustrate trends and give a good broader view on what is going on in your infrastructure.
Both heatmaps are based on the same Use Cases. The sample Use Cases are based on MITRE ATT&CK techniques, where the criticality of the Use Cases is based on the [MITRE ATT&CK tactics](https://attack.mitre.org/tactics/enterprise/), matched to the [Unified Cyber Kill Chain](https://www.csacademy.nl/images/scripties/2018/Paul-Pols---The-Unified-Kill-Chain.pdf). All of the attacks are mapped to the targeted environment, to better illustrate to managers what areas face what kind of problems. This can also illustrate progression of attackers.

## External Threat Heatmap
The External Threat Heatmap illustrates real attacks, where the ones detected/defended are illustrated with a lighter color than attacks that needed Incident Response activity. This is helpful to show what areas of your infrastructure are seeing what kind of attacks.
![External Threat Heatmap](https://github.com/d3sre/Use_Case_Applicability/blob/master/metrics/ExternalThreatHeatmap.PNG)
![External Threat Heatmap Categories](https://github.com/d3sre/Use_Case_Applicability/blob/master/metrics/ExternalThreatHeatmap-categories.PNG)

## Internal Security Heatmap
The Internal Security Heatmap reflects company security problems for configuration, process and product problems that need improvement. They don't include misconfigurations of the SOC to better illustrate what the SOC was externally triggered by. The included categories are "Unannounced administrative/user action", "Detection device/rule configuration error" and "Bad IOCs/rule pattern values".

![Internal Security Heatmap](https://github.com/d3sre/Use_Case_Applicability/blob/master/metrics/InternalSecurityHeatmap.PNG)
![Internal Security Heatmap Categories](https://github.com/d3sre/Use_Case_Applicability/blob/master/metrics/InternalSecurityHeatmap-categories.PNG)