-- CATEGORY
INSERT INTO Category (CategoryID, CategoryName)
VALUES
(NEWID(), 'Fashion'),
(NEWID(), 'Accessories'),
(NEWID(), 'Footwear'),
(NEWID(), 'Home Decor'),
(NEWID(), 'Beauty');

-- PAYMENT METHOD
INSERT INTO PaymentMethod (PaymentMethodID, MethodName)
VALUES
(NEWID(), 'Credit Card'),
(NEWID(), 'Debit Card'),
(NEWID(), 'PayPal'),
(NEWID(), 'Apple Pay');

-- SUPPLIER
INSERT INTO Supplier
(
    SupplierID,
    SupplierName,
    ContactName,
    Email,
    PhoneNumber
)
VALUES
(NEWID(),'Fashion Source Inc.','Emma Johnson',
 '[email protected]','215-555-1001'),

(NEWID(),'Elite Accessories','Michael Smith',
 '[email protected]','215-555-1002'),

(NEWID(),'Modern Home Supply','Sophia Davis',
 '[email protected]','215-555-1003'),

(NEWID(),'Trendy Apparel Group','Daniel Brown',
 '[email protected]','215-555-1004'),

(NEWID(),'Premium Footwear Co.','Olivia Wilson',
 '[email protected]','215-555-1005');

-- CUSTOMER
INSERT INTO Customer
(
    CustomerID,
    FirstName,
    LastName,
    Email,
    PhoneNumber,
    HasAccount,
    RegistrationDate
)
VALUES
(NEWID(),'James','Miller',
 '[email protected]','267-555-0001',1,GETDATE()),

(NEWID(),'Ava','Garcia',
 '[email protected]','267-555-0002',1,GETDATE()),

(NEWID(),'Liam','Anderson',
 '[email protected]','267-555-0003',0,NULL),

(NEWID(),'Mia','Martinez',
 '[email protected]','267-555-0004',1,GETDATE()),

(NEWID(),'Noah','Thomas',
 '[email protected]','267-555-0005',1,GETDATE());

-- CUSTOMER ADDRESS
INSERT INTO CustomerAddress
(
    AddressID,
    CustomerID,
    StreetAddress,
    City,
    State,
    ZipCode
)
SELECT
    NEWID(),
    CustomerID,
    '100 Main Street',
    'Philadelphia',
    'PA',
    '19104'
FROM Customer;
