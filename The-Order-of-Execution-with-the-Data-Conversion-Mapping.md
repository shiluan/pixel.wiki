
## The Problem
Pixel's data conversion mapping entries are executed in an order. The orders are set up according to categories determined by mapping_code and reference_code. the order is currently assigned manually by the mapping entry author. this is tedious and problematic. they already have many failure incidents due to wrong order configuration. when the situations happen, it often requires a fair amount of time and effort to find and fix the issue.


## Proposition
My first idea is trying to automate the order parameter. my first development iteration is based on assumption that, yes, it can be automated. based the formula it can identify all dependencies. but later, a failure incident raise a new difficulty - even a type of entries depends on anther based on the formulas, it actually has another level of decision: depending-befor or depending-after. this variable gas to be manually configured.
so the conclusion is: it can't be automated.


## partial ordered set sorting 
among mapping categories is a partial order, and the file load algorithm uses it to determine the order of mapping execution. the status quo is they are assigned manually by the author of the mapping records. this is prone to error as well as an extra tedious work. we created two algorithms: the first is to validate the current orderring; the second is to generate ordering automatically. We used Kahn's toplogical sorting algorithm in SQL script.  



## --order validator
sp_tool_validate_order @mapcode
this method first produre an order and validate the current order
- @dependency
- @defined_order
- validate_defined_order @defined_order, @dependency






## validate the order

As demonstrated below, table-1 shows the dependency: refcode1 -> refcode2. i.e. refcode2 depends on refcode1. for mapping entries under mapping code 'TOA-NYL'; table-2 shows the currently defined process order with refcodes. clearly, the current defined order is incorrect because according to table-1, Pool_name, for example, should be processed after STATE_ISS but it is the other way around.

```
table-1:

select * from ufn_tool_refdep_all() where dep >0 and MappingCode = 'TOA-NYL'
---------------------------------------------------------------------------------
MappingCode	RefCode1	RefCode2	Dep
TOA-NYL	CESS_AUTOFAC_SW	POOL_NAME	1
TOA-NYL	CESS_AUTOFAC_SW	BILLING_ID	1
TOA-NYL	CESS_AUTOFAC_SW	TREATY_ID	1
TOA-NYL	STATE_ISS	EXPIRY_AGE	1
TOA-NYL	STATE_ISS	POOL_NAME	1
TOA-NYL	STATE_ISS	REN_PERIOD	1
TOA-NYL	STATE_ISS	BILLING_ID	1
TOA-NYL	STATE_ISS	PRODUCT_TYPE	1
TOA-NYL	STATE_ISS	TREATY_ID	1
TOA-NYL	STATE_ISS	CEDANT_RIDER_NAME	1
--------------------------------------------------------------------------------

table-2:

SELECT ReferenceCode, ProcessOrder FROM AssumedDataMapping
where MappingCode = 'TOA-NYL' --'TOA-PRU'
group by ReferenceCode, ProcessOrder
order by ProcessOrder

------------------------------------------------------------------------------
ReferenceCode	ProcessOrder
DB_OPTION	4
POOL_NAME	5
CESS_UW_METHOD	6
MODE	7
LOB	8
REINS_TYPE	9
SMK_CODE1	10
SMK_CODE2	11
PRODUCT_TYPE	12
REN_PERIOD	13
EXPIRY_AGE	14
CEDANT_PLAN_NAME	15
CEDANT_RIDER_NAME	16
TREATY_ID	17
BILLING_ID	18
TRANS_TYPE	19
UW_CLASS1	20
UW_CLASS2	21
STATE_ISS	23
STATE_RES	23
JOINT_TYPE	24
POLICY_STATUS	25
CESS_AUTOFAC_SW	26
CESS_GENDER1	27
CESS_GENDER2	28
INS_STATUS1	29
INS_STATUS2	30


```




## Reference:

Kahn's algorithm: 
https://en.wikipedia.org/wiki/Topological_sorting

-- from a directed network produce an order solution

