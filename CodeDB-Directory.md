COND = condo
COOP = Coop
CNDP = condop


M=Manhattan
B=Brooklyn
Q=Queens
X=Bronx

U_Bed from Building 
U_Unit from Building

Date_COE from listing = Closing date
Date_CONT from listing = Contract date
Date_last_MOD from listing = Last Modified
Date_list from listing = on marekt day 不一定ＯＮ　ＭＡＲＫＥＴ
Date_Publish from lising = formally on the market by brokers

Price_current = last price on the market 
-- Price_Sale from listing = closing price  Price_Sale from Broker's report and not confirmed by ACRES. 
   Limo.propmain.SREA in ('A') represent that the closing price has been confirmed by ACRES. 

Prop_Type from listing = Property type and its sale type
4 category
Apartment Sale
Apartment Rental
Building Sale
Building Rental

SREA from Listing = 
E = not sure price, but using last listing price as sold listing price. 
A = Confirmed closing price but don't have record sale yet

STAUS from list = Listing status
ACTV = Active listing
APPO
BAPD = Board Approve
BOM = Back on Market
CSGN = Contract Signed
D
EXPD = Expired
LEAD = Lead
NREL
OFAC = Offer Accepted
POTM = Permant Off Market
RNTD
RNTO
SLDC = Closing by Elliman Agent
SLDO = Closing by other Agent
TOTM = 'Temp Off Market

RNTD: Rental seller or buyer side is DE agent. 
RNTO: Rental no DE agent involved

#New Development control field
ISNULL(P.NEW_DEV, '') != 'Y'
and ISNULL(B.NEW_DEV_YN, '') != 'Y'
