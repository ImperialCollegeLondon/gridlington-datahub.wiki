# Description of Opal data

The Opal data is comes from the Opal-RT model while it is running.

Opal first extracts the [[Wesim data]] and re-formats it by mapping five regions to 36 nodes using a proper ratio, and picks out 7 hours of data for running the model. The entire model will run for exactly 7 minutes, i.e., one real minute represents one hour in the simulation.

## General Structure

Suggest choosing a Pandas DataFrame with column names from the table below and a time index for each new row of data that comes in.

Open questions:
- What are the [last few elements of `data1`](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/BMStart.py#L414) (index > 41) that are not labelled in the table below?
- Can we get the value for the time index from Opal-RT or is it arbitrary and can bet set to whatever we choose?
- Confusion about the data for `data1[5:15]` assigned from [here](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/BMStart.py#L377).
- Issue with 0-based and 1-based indexing when comparing `data1` to the below table.
- What is `data2` defined [here](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/BMStart.py#L426)?

## [Yue's current visualisation](https://github.com/yuezhu71/IDLES_python)

The code is broken up into 3 main components:
- `BMStart.py` is the main function for Opal-RT real-time simulation.
- `UDP_Server1.py` and `UDP_Server2.py` are two web interfaces based on streamlit. They should be run through the command `streamlit run UDP_Server*.py`.
- `UDP_Client.py` is used for testing the interface: it will send mock data to the UDP servers so that Opal-RT model does not need to be enabled everytime when testing the interface.

The model is initialised and run in [this section of code](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/BMStart.py#L164).

The mock data is sent from [this line in UDP_Client](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/UDP_Client.py#L77) and further down inside the loop every 0.5 seconds.

The time index Yue uses for the visualisation is set to some time in 2035 [here](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/UDP_Server.py#L151).

Every 7.5s in real world, a list of data is sent to the visualisation interface through UDP communication. That process occurs inside [this if statement](https://github.com/yuezhu71/IDLES_python/blob/main/BalanceMechanism/BMStart.py#L369), where you can see the `data1` variable is populated by getting the data by name and then sent to the streamlit-based vis tool. This list describes the list of data (note that the `data1` variable is 45 elements long with the last few elements being EV-related):

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><div align="center" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">

Index | Variable
-- | --
1 | k-th data frame
2 | Time of the model in seconds
3 | Total generation in GW
4 | Total Demand in GW
5 | Total offshore generation in GW
6 | NaN
7 | NaN
8 | Value of Trade in Intra-day Market in £
9 | Procured Generation from Intra-day Market in MW
10 | Procured Demand from Intra-day Market in MW
11 | Procured Storage from Intra-day Market in MW
12 | Procured Generation from Balancing Mechanism Market in MW
13 | Procured Storage from Balancing Mechanism Market in MW
14 | Procured Storage from Balancing Mechanism Market in MW
15 | Expected offshore wind generation in MW (expected)
16 | Real offshore wind generation in MW
17 | Battery generation in GW
18 | Interconnector power in GW
19 | Offshore wind generation in GW
20 | Onshore wind generation in GW
21 | Other generation in GW
22 | Pump generation in GW
23 | PV generation in GW
24 | Nuclear generation in GW
25 | Hydro generation in GW
26 | Gas generation in GW
27 | expected demand in GW
28 | real demand patheration in GW
29 | Value of Trade in Balancing Mechanism in £
30 | Total accepted power from Balancing Mechanism in MW
31 | Expected Gridlington Demand in MW
32 | Real Gridlington Demand in MW
33:39 | Gridlington house hold acctivity (Work, Study, Home Care, Personal Care, Shopping, Leisure, Sleep) in number
40 | Expected EV charging power in Gridlington in MW
41 | Real EV charging power in Gridlington in MW

</div><p class="MsoNormal" style="margin: 0cm 0cm 8pt; line-height: 15.693334px; font-size: 11pt; font-family: Calibri, sans-serif; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><span style="font-family: &quot;Calibri Light&quot;, sans-serif;"><o:p> </o:p></span></p></html>

