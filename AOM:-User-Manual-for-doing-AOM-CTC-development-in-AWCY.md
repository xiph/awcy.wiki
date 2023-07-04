Author: vibhoothi \<mindfreeze at videolan dot org\>
# * WIP DOCUMENT*


#  Introduction

This wiki page serves as a guide on how to use AWCY for AOMedia use cases, specifically, 
- Submitting a CTC run with a CTC configurations 
- Submitting a run with a different build configuration 
- Generation of CTC results for existing or submitted AWCY runs
- Downloading a job for browsing/analysing locally
- Common FAQs of AWCY usage

# Getting started with AWCY
AWCY (AreWeCompressedYet) is a platform which is currently designed for doing compression evaluation with specific configurations to compare Codec A with Codec B. 

The canonical URL of AWCY is located at https://beta.arewecompressedyet.com

![Screenshot 2023-07-04 at 23 45 54](https://github.com/xiph/awcy/assets/10833993/d71f0731-6370-4191-b714-97762f3cb2f5)

The source code is split as frontend and backend, 
+ Frontend. https://github.com/xiph/awcy
+ Backend. https://github.com/xiph/rd_tool


## Submitting a CTC run
The current AOM-CTC[1][2] consists of videos spanning from 270p to 4K HDR and with multiple coding configurations (e.g, Random-Access, Low-delay, All-Intra, adaptive-streaming). 

### Steps to submit a job with a certain coding configuration.
1. Log in to AWCY with the given API Password [Refer to FAQ-Q1 if you want to obtain one]
2. Click on "Submit New Job" under the "Active Runs" tab.
3. Fill-in run-information 

![image](https://github.com/xiph/awcy/assets/10833993/2d5ee19b-0395-4de5-8bf5-8d27775f299d)

4. Submit the job

### How to fill run information before submission
1. Make sure the target commit hash is inside the tracking repositories in AWCY [Refere to FAQ-02 to add your upstream to AWCY tracker for a repository]. 
> *Note*: Currently, the commit hash by default is empty, and on-submission of no-commit reference will cause a runtime failure.

2. Add the required CLI and build options to configure the run. 
3. Enter either your IRC nick, or name, or email address. 
> *Note*: Email notification will be coming from `<awcy-noreply@xiph.org>`; Make sure you whitelist this email. For more information on the current email notification frequency, please refer to FAQ-03. 
4. If native CTC QPs are preferred, leave the "custom qualities column" blank. If you prefer a custom set of QP value/values, please provide a "space-separated values" [e.g., `120 130 140 150 160`]
5. Choose the desired CTC-Sets one by one. If the mandatory job is for a given configuration(s), please choose `mandatory` as the set value. While, if All sets in the AOM-CTC are required for testing, please choose `All`.
6. Choose the desired CTC configuration [RA, LD, AI] one by one. If All configuration is chosen then the RA job will be Sequential GOP instead of parallel GOP. If parallel-GOP for RA job is specified, please select appropriate from the drop-down menu.


# References
[1]: CTCv4.0, CWG-C097, https://groups.aomedia.org/g/wg-codec/files/InputDocuments/C2022/CWG-C097/CWG-C097_AV2_CTC_v4.pdf [Protected]; 

[2]: CTCv2.0, https://aomedia.org/docs/CWG-B075o_AV2_CTC_v2.pdf [Public]
