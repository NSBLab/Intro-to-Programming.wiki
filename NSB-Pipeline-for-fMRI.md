# NSB Pipeline for fMRI
1. BIDSify your data
2. fMRIPrep your data
	- Include fieldmaps or reverse phase-encoded images where possible
3. Melodic (FSL)
	- BBR is ideal
   	- Ensure many of the preprocessing steps that would have already been done by fMRIPrep is not run again by Melodic
4. ICA Fix
	- Train the model on a subset of your specific data rather than rely on the weights available
5. Quality Control
	- Look at your data and go through quality conrol metrics

- Notes on multiecho data: If your data are multi echo, you will need to run fMRIPrep on each echo separately using the `–me-output-echos` argument, and use tedana to denoise and combine the echos into one representation.
- Notes on multiband data: Ensure slice timing correction _is **off**_. Leaving this on can cause issues. We do not need slice timing if the TR is under 1 sec.


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ctoby/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ctoby/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;}
.xl64
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#F2CEEF;
	mso-pattern:black none;}
.xl65
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#DAE9F8;
	mso-pattern:black none;}
.xl66
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#83CCEB;
	mso-pattern:black none;}
.xl67
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#E49EDD;
	mso-pattern:black none;}
.xl68
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#CAEDFB;
	mso-pattern:black none;}
.xl69
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#ADADAD;
	mso-pattern:black none;}
.xl70
	{font-weight:700;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;}
.xl71
	{font-family:"Times New Roman", serif;
	mso-font-charset:0;
	background:#D0D0D0;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


SAMPLE   SIZE | SINGLE BAND | SINGLE ECHO | PIPELINE
-- | -- | -- | --
Small (e.g. <100 subjects) | Yes | Yes | fMRIPrep + ICA-AROMA + Friston24R + WMSR +CSFSR +GMSR +   Physiological Noise Filtering
  |   | No | fMRIPrep + tedana + Friston24R + WMSR +CSFSR +GMSR +   Physiological Noise Filtering
  | No | Yes | fMRIPrep (STC off) + ICA-AROMA + Friston24R + WMSR +CSFSR   +GMSR + Physiological Noise Filtering
  |   | No | fMRIPrep (STC off) + tedana + Friston24R + WMSR +CSFSR +GMSR+   Physiological Noise Filtering
Large (e.g. >100 subjects) | Yes | Yes | fMRIPrep + ICA-FIX + Friston24R + WMSR +CSFSR +GMSR +   Physiological Noise Filtering
  |   | No | fMRIPrep + tedana + Friston24R + WMSR +CSFSR +GMSR +   Physiological Noise Filtering
  | No | Yes | fMRIPrep (STC off) + ICA-FIX + Friston24R + WMSR +CSFSR +GMSR   + Physiological Noise Filtering
  |   | No | fMRIPrep (STC off) + tedana + Friston24R + WMSR +CSFSR +GMSR+   Physiological Noise Filtering



</body>

</html>



