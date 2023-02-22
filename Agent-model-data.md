# Description of Agent model data

The Agent-based demand simulator produces two types of data:
- **Baseline** - the pre-computed baseline demand profile for a particular scenario (in the future, they hope to move towards 'computing' the baseline once requested).
- **STEPXX** - data that results from a DSR request.

Currently, a lot of the actual modelling functionality is suppressed to enable second-level speed of computation. This is something they plan to modify so they can achieve the original/intended modelling capabilities while retaining the current speed of computation.

## Energy Demand Simulator APIs

### Baseline

The Baseline data can be pulled from the Simulator API by making the following call:

`http://143.198.239.72/GRIDLINGTON/BASELINEv9?Scenario=1&User=IDLES&Password=IDLES_2022&toFTP=TRUE` - (Query parameters used here as example)

Options can be set using query parameters, as detailed in this table:

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

Attributes | Permissible values | Meaning
-- | -- | --
Scenario | `int` value 1-4  | Indicates which different baseline scenario to output (more details below).
User | `IDLES` |
Password | `IDLES_2022` |  
reportDetail | `FALSE` (Default), `TRUE` | If `TRUE`, extra data is reported (see Output section).
toFTP | `FALSE` (Default), `TRUE` | If `TRUE`, exports data as `.zip` file to FTP server. If `FALSE`, output is `.json` file.

</div><p class="MsoNormal" style="margin: 0cm 0cm 8pt; line-height: 15.693334px; font-size: 11pt; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span style="font-family: &quot;Calibri Light&quot;, sans-serif;"><o:p> </o:p></span></p></html>

The 4 scenarios that can be specified for the `Scenario` parameter are as follows:
- **1**: ca. 3800 EVs, batter state 50%
- **2**: ca. 1200 EVs, batter state 50%
- **3**: ca. 550 EVs, batter state 50%
- **4**: ca. 1200 EVs, batter state is random (uniformly)

### DSR

A DSR request can be made using the following API call:

`http://143.198.239.72/GRIDLINGTON/DSRv9?User=IDLES&Password=IDLES_2022&input=Baseline&startDSR=100&endDSR=150&reportStart=1&reportEnd=1440&amount_ind=4&DSR_price_inc=0.01&DSR_price_red=0.01&DSR_resid_factor=4&spreadDSR=180&stepName=STEP1&reportDetail=FALSE&toFTP=TRUE` - (Query parameters used here as example)

Options can be set using query parameters, as detailed in this table:

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

Attributes | Permissible values | Meaning
-- | -- | --
User | `IDLES` |
Password | `IDLES_2022` |  
input | `Baseline_1` (Scenario 1), `Baseline_2` (Scenario 2), `Baseline_3` (Scenario 3), `Baseline` (Default: Scenario 3) | Input state of the system. If `Baseline`, no parameter is specified. Otherwise, name provided for `stepName` in previous iteration should be provided to begin from that state.
startDSR | `int` value 1-1440 | DSR start time of day. `1` = 04:00.
endDSR | `int` value 1-1440, but must be > `startDSR` | DSR end time of day. `1` = 04:00.
reportStart | `NULL` (Default: `1`), `int` value 1-1440 | Start time of day for which results will be reported.
reportEnd | `NULL` (Default: `1440`), `int` value 1-1440, but must be > `reportStart` | End time of day for which results will be reported.
amount_ind | `int` value 1-11 | (See below for details)
DSR_price_inc | `float` value >0 (Default: £0.01) | Unit price per increase in the demand per kWh.
DSR_price_red | `float` value >0 (Default: £0.01) | Unit price per reduction in the demand per kWh.
DSR_resid_factor | `int` value >0 | The multiplier on DSR_price_inc that guides unit cost of residential DSR (`DSR_resid`? Not sure where this value is).
spreadDSR | `int` value >1 | Time (in minutes) over which the DSR demand amount is spread.
stepName | `str` value | Name of the output state file, to be used as input in subsequent iterations.
cleanMemory | `FALSE` (Default), `TRUE` | If `TRUE`, removes all 'state' files from the server (except the baseline).
reportDetail | `FALSE` (Default), `TRUE` | If `TRUE`, extra data is reported (see Output section).
toFTP | `FALSE` (Default), `TRUE` | If `TRUE`, exports data as `.zip` file to FTP server. If `FALSE`, output is `.json` file.

</div><p class="MsoNormal" style="margin: 0cm 0cm 8pt; line-height: 15.693334px; font-size: 11pt; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span style="font-family: &quot;Calibri Light&quot;, sans-serif;"><o:p> </o:p></span></p></html>

The 11 scenarios that can be specified for the `amount_ind` parameter are as follows:
- **1**: Increase by 1.0 MW
- **2**: Increase by 0.5 MW
- **3**: No change
- **4**: Reduce by 0.5 MW
- **5**: Reduce by 1.0 MW
- **6**: Reduce by 1.5 MW
- **7**: Reduce by 2.0 MW
- **8**: Reduce by 2.5 MW
- **9**: Reduce by 3.0 MW
- **10**: Reduce by 3.5 MW
- **11**: Reduce by 4.0 MW