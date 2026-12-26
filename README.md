# Initial Exploration
2024-10-18

### USPTO Data 
[Folder USPTO_Data](https://github.com/yueyun-zhang/Data-Work/tree/main/USPTO_Data) contains some data initial exploration using data from USPTO. UPSTO has three different public use datasets, including downloadable tables from USPTO website and downloadable and API from Patentsivew - a third party data host. Among the three options, data hosted by Patentsview has the most documentation. The methodology of how Patentsview built and improve the dataset is well documentated. The initial intent is to replicate some basic facts about US patents used in previous research and publications. Data is imperfect. The raw data contains empty cells and duplicates. Adding correction for such actually contradicts to data work by previous researchers. In the work file under USPTO_Data, I have also added the general trends of patents filed at USPTO segmented by countries including China, Canada, France and Japan. The data work shows trends:
1.China has been massively applying for IP worldwide
2.Sharp decline in patent application during COVID-19 outbreak (2020)

### Research Proposal on IPR of Basic Research in Two-Countries Setup
[Folder_IPR_Two_Countries](https://github.com/yueyun-zhang/Data-Work/tree/main/IPR_Two_Countries) contains the work in progress in drafting a research proposal on IPR of Basic Research in Two-Countries Setup. The intent is to investigate the impact of retaining or not intellectual property rights (IPR) of basic research in one country on the dynamics of growth in a two-countries setup. Current literature is focused on closed economy. As highlighted by empirical evidence, the linkage between productivity and wage is rather weak in smaller and more open economy. Previous literature shows that the linkage between productivity and wage may be determined by global driving forces rather than domestically. The proposed research aims to assess theoretically and quantitatively the impact of IPR basic in a two-countries setup on employment and productivity. It will attempt to consider local IP retention as a policy tool. 

The folder contains a [PDF file (proposal)](https://github.com/yueyun-zhang/Data-Work/blob/main/IPR_Two_Countries/IPR_Two_Countries_Draft.pdf) and a Jupyter notebook [(Data and simulation work)](https://github.com/yueyun-zhang/Data-Work/blob/main/IPR_Two_Countries/Data_Simulation_Work.ipynb).


#Motivation

Canada subsidizes the training of highly skilled researchers, and multinationals open labs here to hire them. Some of those researchers later leave for the US. The usual explanation is that individuals leave for better jobs. Preliminary patent data suggest otherwise:

Most inventors who move from Canada to the US do so within the same firm.
In Canada, those who change employers are not more likely to move to the US.
Inventors who stay in Canada rarely change employers, yet 56% of those who move later do.

Inventors don't change jobs to reach the US. They reach the US, and then they change jobs.

#Research question

How do labour market frictions and the ability of multinationals to move workers across borders jointly determine how much talent a country keeps?

#Why a search model

The difference in job changing suggests that matching offers arrive less often in Canada than in the US. Firms' hiring in Canada also depends on being able to transfer workers later. So limiting transfers could keep more inventors here, but also reduce hiring. Weighing the two requires an equilibrium model.
