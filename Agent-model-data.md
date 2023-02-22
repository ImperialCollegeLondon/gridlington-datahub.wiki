# Description of Agent model data

The Agent-based demand simulator produces two types of data:
- **Baseline** - the pre-computed baseline demand profile for a particular scenario (in the future, they hope to move towards 'computing' the baseline once requested).
- **STEPXX** - data that results from a DSR request.

Currently, a lot of the actual modelling functionality is suppressed to enable second-level speed of computation. This is something they plan to modify so they can achieve the original/intended modelling capabilities while retaining the current speed of computation.

## Energy Demand Simulator APIs

The Baseline data can be pulled from the Simulator API by making the following request: `http://143.198.239.72/GRIDLINGTON/BASELINEv9?Scenario=1&User=IDLES&Password=IDLES_2022&toFTP=TRUE`

Options can be set using query parameters, as detailed in this table:

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

Attributes | Permissible values | Meaning
-- | -- | --
Scenario | 1, 2, 3, 4 | Indicates which different baseline scenario to output. (More details below)
User | IDLES |
Password | IDLES_2022 |  
reportDetail | FALSE (default), TRUE | Should some extra data be reported? (See table of data values)
toFTP | FALSE, TRUE | If true, exports data as `.zip` file to FTP server. If false, output is `.json` file. | 

</div><p class="MsoNormal" style="margin: 0cm 0cm 8pt; line-height: 15.693334px; font-size: 11pt; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span style="font-family: &quot;Calibri Light&quot;, sans-serif;"><o:p> </o:p></span></p></html>

