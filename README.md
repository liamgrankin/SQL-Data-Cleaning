## Formatting the Dates
When we look at the <code>SalesDate</code> column, we can see they have unnecessary digits at the end of the date.

<img width="176" height="252" alt="image" src="https://github.com/user-attachments/assets/75abaceb-97ad-4e85-b00e-267699f37a9d" />

To fix this, I can simply convert the columns format and update the table:
```
Select salesDate_updated, CONVERT(Date,SaleDate)
From housing

Update housing
SET SaleDate = CONVERT(Date,SaleDate)
```
## Filling in Null values
Another glaring concern in the data is the null values in <code>PropertyAddress</code> column. As we can see, each <code>ParcelID</code> is not unique, and can be tied to many different UniqueIDs. 
However, within each row, the <code>ParcelID</code> and <code>PropertyAddress</code> should always match. Therefore, we can find any values with missing <code>PropertyAddress</code> and fill in the null value
using the property address associated with that <code>ParcelID</code>.

To do this, we perform a self-join to find all the null property addresses and their associated values.
```
select 
	h2.ParcelID
	,h1.PropertyAddressl
	,h2.PropertyAddress 
from housing h1
inner join 
	housing h2 on h1.ParcelID = h2.ParcelID and h1.UniqueID != h2.UniqueID
where h2.PropertyAddress is null
```
<img width="465" height="235" alt="image" src="https://github.com/user-attachments/assets/4c414548-4c41-4054-9a2c-76b242efcecd" />

Now we can populate those values with the correct address:
```
update h1
set PropertyAddress = isnull(h1.PropertyAddress,h2.PropertyAddress)
from housing h1
inner join 
	housing h2 on h1.ParcelID = h2.ParcelID 
	and h1.UniqueID != h2.UniqueID
where h1.PropertyAddress is null

```
We can see that there are now no null values for <code>PropertyAddress</code>

<img width="151" height="42" alt="image" src="https://github.com/user-attachments/assets/720dc86d-0491-4cdc-97f1-2884b01ed8b2" />

## Splitting Address into multiple columns
Since SQLServer does not have a built in split_part() function, we can use SUBSTRING() to break the addresses into multiple columns:
```
select 
substring(PropertyAddress,1,charindex(',',PropertyAddress) - 1) as address 
,substring(PropertyAddress,charindex(',',PropertyAddress) +1, len(PropertyAddress)) as address 
from housing
```
<img width="252" height="385" alt="image" src="https://github.com/user-attachments/assets/e6646087-ecb6-4ec1-8834-a4570f8c5d40" />

Then we can alter the table to have the split information

```
ALTER TABLE housing
Add PropertyStreet Nvarchar(250)

Update housing
SET PropertyStreet = substring(PropertyAddress,1,charindex(',',PropertyAddress) - 1)

ALTER TABLE housing
Add PropertyCity Nvarchar(250)

Update housing
SET PropertyCity = substring(PropertyAddress,charindex(',',PropertyAddress) +1, len(PropertyAddress))
```
For the Owner address we can use another method PARSENAME, demonstrating another way to split the strings into multiple columns and then update the table again using <code>ALTER TABLE</code>

```
select 
PARSENAME(REPLACE(OwnerAddress,',','.'),3) street
,PARSENAME(REPLACE(OwnerAddress,',','.'),2) city
,PARSENAME(REPLACE(OwnerAddress,',','.'),1) state
from housing
where owneraddress is not null
```

<img width="300" height="409" alt="image" src="https://github.com/user-attachments/assets/d9cd3a92-5f02-4aa1-9714-42340dbcc96d" />

## Standardizing Formatting
Now we want to make sure the "Yes/No" value for SoldAsVacant is in a standdard format
We can see that there are various formats used in the column. 

<img width="165" height="96" alt="image" src="https://github.com/user-attachments/assets/45a7436e-190c-4f1e-bd2b-d57fd7ff89dc" />

By using a <code>CASE WHEN</code> statement we can update the table to only have <code>Yes</code> or <code>No</code> as values
```
UPDATE housing 
set SoldAsVacant = 
	case 
	when SoldAsVacant = 'Y' then 'Yes'
	when SoldAsVacant = 'N' then 'No'
	else SoldAsVacant
	end
```
<img width="168" height="62" alt="image" src="https://github.com/user-attachments/assets/b65a73d5-18b5-4bde-be1f-4edb1a7d5cf4" />

## Removing Duplicates
By using the below code we can use a window function to find any duplicates based on multiple rows containing the same <code

```
with cte as (select 
	*,
	row_number() over (
	partition by 
		ParcelID,
		PropertyAddress,
		SalePrice,
		SaleDate,
		LegalReference
	order by 
		UniqueID) row
from housing
)

delete from cte where row >1
```
Now we can double check there are no duplicates
```
select count(*) "duplicates" from cte where row_num >1
```

<img width="105" height="39" alt="image" src="https://github.com/user-attachments/assets/d8ef8e38-f8eb-44ed-8067-a4e74218b4da" />

## Dropping unused columns

Finally we can drop the unneceessary columns now that we have split the address information into several columns:
```
ALTER TABLE housing
DROP COLUMNM OwnerAddress, PropertyAddress
```
