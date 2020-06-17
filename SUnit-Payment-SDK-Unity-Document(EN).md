[toc]

# Integration Guidance

<a name="config_description_link"></a>
## 1. Config Settings

### 1.1 Integration Environment Address


| Environment  | Address   |
| ------ | ------------ |
| Test  |  https://pay-gate-uat.shareitpay.in/aggregate-pay-gate/api/gateway  |
| Prod  | https://pay-gate.shareitpay.in/aggregate-pay-gate/api/gateway   |

### 1.2 Get the Merchant ID and Secret Key

The Merchant ID and Secret Key required for disbursement integration can be obtained on the "Config"- "Settings" page through the Merchant Management Platform.
Through Merchant Management Platform, Merchant can obtain two sets of different Merchant ID and Secret Key for Testing and Production environments. The Secret Key of Testing environment can be generated directly, but the Secret Key of Production environment can only be generated after the contract is signed.
Please keep the Secret Key properly. If you accidentally leak the key, please reset the key on the "Config" page in time.


### 1.3 Acquire Sample Program Package

Merchant needs to provide a callback URL to SHAREit Pay, which will be called by SHAREit  Pay servers when notifying the disbursement result.
The URL can be submitted by calling the corresponding parameter of the disbursement interface, or can be set through the Merchant Management Platform. The callback URL submitted by the disbursement interface has higher priority than the URL which set by the Merchant Management Platform.
Merchant can configure the callback URL on the "Config"-"Settings" page through the Merchant Management Platform.

<a name="sign_method_link"></a>
## 2. Authentication Keytool

*MD5 signature applies to all requests made through the API interface, and the Token is only applicable to the Android SDK call request.*

> MD5 signature

### 2.1 Concat a stringA

Put all the data sent or received as a collection M；
Sort all of the non-empty parameter values in the collection M and according to the parameter name ASCII code from small to large (dictionary order)；
Using the URL key-value pair format (ie key1=value1&key2=value2...)  to concatenate the collection M into the string A.

*<font size=2 color=red>Please pay attention to the following rules:
1.Parameter names are sorted by ASCII code from small to large (dictionary order);
2.Parameter names are case sensitive;
3.When the verification call returns or SHAREit Pay actively notifies the signature, the transmitted sign parameter does not participate in the signature, and the generated signature is verified with the sign value;
4.SHAREit Pay interface may add fields, and the extension field needs to be supported when verifying the signature;
5.When the value of the parameter is null, it does not participate in the signature; But it participates in when it's an empty string ("").
6.For the data body in the SHAREit Pay response, check is allowed. For details, see the check example.
</font>*

### 2.2 Encrypt a stringA

Put the key in the last stitch of stringA, then the stringSignTemp string is obtained;
The MD5 operation is performed on the stringSignTemp, and then all characters of the obtained string are converted into uppercase to obtain the signValue

In the current sample program, SHAREit Pay provides a toolkit for signing (SignMD5Utils.java), which is called as follows. The merchant can call this method to generate a signature based on the actual request parameters.（[Demo Download](#sample_codes)）

### 2.3 Signing example（Merchant request parameter signing）

Assume the parameters transmitted are as follows：

```java
params = {
        "bizType": "payTransQuery",
        "merchantId": "SP4189603",
        "version": "2.1",
        "orderId": "1535433516149"
}
```
Merchant secret key：rqDaYMfPklU4Ga5n
**If you use the package checking and encapsulation tool provided by SHAREit Pay, you can directly pass in the parameters and keys and call to generate a signature：**

```java
sign = signForMD5(params, "rqDaYMfPklU4Ga5n");
```
Complete parameter assembly。

**If the development language does not provide the corresponding package and check and sign tool class, follow the steps below to complete the signing：**
- Sort the parameters according to the format of key = value, and the ASCII dictionary order of the parameter names is as follows：

```java
A = "bizType=payTransQuery&merchantId=SP4189603&orderId=1535433516149&version=2.1";
```
- Get the signature (where the method to get the md5 value of the string is: MD5 ())：

```java
signTemp = A + "&key=AvCsZGBXewShPt8M"
sign = MD5(signTemp).toUpperCase() //Signed value is "1608D2F69FF80427B9FAA1F025E21603"
```
- Assembly request parameters

```java
{
        "bizType": "payTransQuery",
        "merchantId": "SP4189603",
        "version": "2.1",
        "orderId": "1535433516149",
        "sign": "1608D2F69FF80427B9FAA1F025E21603"
}
```

### 2.4 Sample verification example (Merchant accepts SHAREit Pay server response or callback notification)

Note：Merchants accepting ** SHAREit Pay server response verification check only need to check the parameters in the data body **, the callback notification can directly check the request parameters accepted by SHAREit Pay notification。
If the response to the order query is：
```java
{
    "data": {
        "amount":"1.00",
        "tradeNo": "TRADE20190814080829664128262",
        "orderId": "test_orderId_001",
        "sign": "8BF621FAD5839DB823CFCCFB364FC174",
        "errorCode": "E001",
        "currency": "INR",
        "errorMsg": "time out",
        "status": 2
    },
    "bizCode": "0000"
}
```

The parameters that need to be checked are as follows：
```java
{
        "amount":"1.00",
        "tradeNo": "TRADE20190814080829664128262",
        "orderId": "test_orderId_001",
        "sign": "8BF621FAD5839DB823CFCCFB364FC174",
        "errorCode": "E001",
        "currency": "INR",
        "errorMsg": "time out",
        "status": 2
}
```

Merchant secret key: key = rqDaYMfPklU4Ga5n
**If you use the package checking and encapsulation tool provided by SHAREit Pay, you can directly pass in parameters and keys, and call to verify the signature：**
```java
sign = "8BF621FAD5839DB823CFCCFB364FC174";
successflag = verifyForMD5 (params,  sign，"rqDaYMfPklU4Ga5n");
```
successflag = true (Passed)， successflag = false (Failed)。

If the development language does not provide a response encapsulation and verification tool class, follow these steps to complete the signing：
- Sort the parameters according to the format of key = value, and the ASCII dictionary order of the parameter names is as follows：

```java
A = "amount=1.00&currency=INR&errorCode=E001&errorMsg=time out&orderId=test_orderId_001&status=2&tradeNo=TRADE20190814080829664128262";
```
- Get the signature (where the method to get the md5 value of the string is: MD5 ())：

```java
signTemp= A + "&key=rqDaYMfPklU4Ga5n"
newSign = MD5(signTemp).toUpperCase()//Signed value is "0649DEF0CFE2721071DC6E5107E21F1B"
```
- Match signature
Determine whether the response or request parameter sign is equal to newSign.

<a name="get_token_link"></a>
## 3. Fetch Token

*Before the merchant places an order in the SDK, fetch token is required for security reasons. The token should be obtained by the merchant's server to the SHAREit Pay server and returned for the merchant to place an order.*

### 3.1 Request parameters

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>30</td><td>Merchant ID (assigned by SHAREit Pay)</td><td>SP4189603</td></tr><tr><td>bizType</td><td>String</td><td>Yes</td><td>30</td><td>Business type of the request. It needs to be passed with value “token”here</td><td>token</td></tr><tr><td>version</td><td>String</td><td>Yes</td><td>5</td><td>API version, currently always pass“1.0”</td><td>1.0</td></tr><tr><td>secretKey</td><td>String</td><td>Yes</td><td>64</td><td>Merchant security key (assigned by SHAREit)</td><td>ca8ab4754d2ce6ef</td></tr></table>

### 3.2 Response

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Description</td><td>Sample</td></thead></tr><tr><td>bizCode</td><td>String</td><td>Yes</td><td>biz Code</td><td>0000</td></tr><tr><td>message</td><td>String</td><td>Yes</td><td>message</td><td>success</td></tr><tr><td>displayMsg</td><td>String</td><td>Yes</td><td>display message</td><td>success</td></tr><tr><td>data</td><td>String</td><td>Yes</td><td>token</td><td></td></tr></table>

### 3.3 Example

>Request parameters

```json
{
    "merchantId" : "SP4189603"
    "bizType" : "token"
    "version" : "1.0"
    "secretKey" : "ca8ab4754d2ce6ef"
}
```

>Response

```json
{
    "bizCode" : "0000",
    "message" : "success",
    "displayMsg" : "success",
    "data" :
"Rdhx+bSZTVQhvUKZnRDFusldVL3FuDWO7sNc9uzjG+5A3jnyVf6oPn48FPqQHrQ8PGIW1gXTIWHPX7xwDi/M36fKdgf+KyHvLCRW1Cpg2y1qbz1qLIeFsoJgdxchxdgE"
}
```

## 4. Protocol Rules

When a merchant integrates SHAREit pay service, all API calls need to follow the following rules:

<table><tr><td>Transmission method</td><td>To ensure transaction security, HTTPS transmission is adopted.</td></tr><tr><td>Submission method</td><td>Submitted by POST</td></tr><tr><td>Data format</td><td>Submit and return data are in application/json format</td></tr><tr><td>Character encoding</td><td> UTF-8</td></tr><tr><td>Signature algorithm</td><td>MD5</td></tr><tr><td>Signature requirements</td><td>The verification signature is required for both request and response. For details, please refer to<font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td></tr><tr><td>Judgment logic</td><td>First judges the return of the protocol field, then judges the return of the business, and finally judges the transaction status.</td></tr></table>

## 5. Simulation Result

In test environment, in order to facilitate debugging treatment procedure of different payment results for merchants in the integration phase, the SHAREit Pay  Payment Cashier Desk provides a setup page for simulated payment results (as shown). When merchant is debugging by choosing any payment method, inputting random payment account and other necessary information for payment (the test environment does not verify the authenticity of the account), eventually all results will be displayed on the page.*

The page shown below provides three payment results: Paid successfully, Payment failed and Pending. Merchants can choose corresponding payment results according to the needs of business process debugging. For merchant App client, no matter what payment result is chosen, callback notification can be received. For merchant server, callback notification can be received only when reaching the final payment state such as paid successfully or payment failed.

<div><img src="https://docs-server.shareitpay.in/server/../Public/Uploads/2019-10-15/5da596065356f.png" width = "325" height = "623" />
*<font size="2">Screenshot</font>*

<span name="sample_codes"></a>
## 6. Demo Download

+ Java version：[SHAREit_Payment_Demo(Java).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-01-20/5e251224506ae.zip "[SHAREit_Payment_Demo(Java).zip")
+ PHP version：[SHAREit_Payment_Demo(PHP).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-01-20/5e2512366f886.zip "[SHAREit_Payment_Demo(PHP).zip")
+ cURL version：[SHAREit_Payment_Demo(cURL).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-01-20/5e2511ea77505.zip "[SHAREit_Payment_Demo(cURL).zip")
+ Ruby version：[SHAREit_Payment_Demo(Ruby).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-01-20/5e25124833bcf.zip "[SHAREit_Payment_Demo(Ruby).zip")
+ Nodejs version：[SHAREit_Payment_Demo(Nodejs).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-01-20/5e25122dd7f8a.zip "[SHAREit_Payment_Demo(Nodejs).zip")
+ Python version：[SHAREit_Payment_Demo(Python).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-01-20/5e2512401331c.zip "[SHAREit_Payment_Demo(Python).zip")
+ C# version：[SHAREit_Pay_Service_Demo(C#).zip](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-02-13/5e44bf8d9b40b.zip "[SHAREit_Pay_Service_Demo(C#).zip")

## 7. Go Live

> Active production environment should meet the two conditions: 1. KYC certified; contract signed.

### 7.1 Test Use cases

After technical integration is completed, it is recommended to test the function according to the following use cases.

#### 7.1.1 Requested Parameters

##### a.Country & Currency

Please confirm whether the countryCode and currency parameters are passed in correctly. [Country & Region Codes](#country_code_link "Country & Region Codes")

- If the countryCode and currency parameters don't match, the order status will fail.
- When accessing payment methods in multiple countries, you need to pay special attention to whether the countryCode and currency parameters are the same.
- If there is a commercial strategy, it is necessary to pay special attention that the amount parameter passed in should be the user's actual payment amount.

#### 7.1.2 Get Order Status

##### a.Configure Callback URL

Please confirm whether the callbackUrl is configured correctly. There are two ways to configure callback URL: 1. through requested parameters; 2.through the Merchant Management Platform.  [Configure Methods](#config_description_link "Configure Methods")
- Correctly configuring the callbackUrl can obtain order status timely.

##### b.Update Order Status

Please confirm whether the order status given by SHAREit Pay is correctly understood and processed.
- You can update order status through asynchronous notification or result query.
- Incorrect understanding of order status may result in loss of funds.
- Order status descriptions as follows：
-- status=0 Pending（not final status）
Customer is paying: Which means you need to wait for the callback notification from SHAREit Pay, or get the latest results of the transaction by query.
-- status=1 Success
Customer has paid successfully: Please provide the customer with the purchased service, such as recharge, goods, membership, etc.
-- status=2 Failure
Customer payment failed: Please handle the order as payment failure, the status of this order will not change to success.

#### 7.1.3 Information Security

##### a.Order Information Storage

Please confirm whether the order information is stored on the server end to avoid user or order data loss.t
- It is recommended to store customers' payments data on the server end to ensure that it will not be lost in the following scenarios.
-- Overwrite installation
-- Customers quit or closes the APP
-- Clear the APP cookie

##### b.Customer Information Security

Please ensure that the customer ID (custId) passed in is unique to avoid revealing the customer's personal information.
- We will recommend the successful payment method based on the custId.
- If the you cannot guarantee the uniqueness of custID, users will see other customers' payment informations.

<I><font size="2" color="red">
If you need SHAREit Pay to assist in the technical integration, please contact your account manager and provide the following information:
1. The APP installation package or H5 link URL which invovled SHAREit Pay checkout
2. Inform the checkout entrance
3. Provide test account
</font>
</I>


### 7.2 Merchant ID, Secret Key, Callback URL of Production Environment

#### 7.2.1 Merchant ID

The merchant ID of production environment is the same as it of testing environments.
Login Merchant Platform and enter [Config] - [Settings] page to get the Merchant ID.
![](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-17/5e70bbfa4f83e.png)

#### 7.2.2. Get the Secret Key of Production Environment

The Secret key of the production environment needs to be regenerated.
Login Merchant Platform and enter [Config] - [Settings] page to generate the secret key.
![](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-17/5e70bc3bbf723.png)

#### 7.2.3 Confugure the Callback URL of Production Environment

The callback URL of the production environment needs to be reset.
There are two ways to configure callback URL:
1. Enter “Config” – “Settings” page of Merchant Platform to config callback URL.
![](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-17/5e70bd5276f29.png)
2. You can configure the callback URL in requested parameters. [More Details](#android_sdk_payment_link "More Details")
Notice: The callback URL configured by the interface has higher priority than the URL which configured by the Merchant Platform.

### 7.3 Service Address of Production Environment Replacement

The service address of the production environment is different from the testing environment. Please pay attention to it.

#### 7.3.1 Service Address

| Service  | Service Address   |
| ------ | ------------ |
| Payment Service  | https://pay-gate.shareitpay.in/aggregate-pay-gate/api/gateway   |

# Payment Service

## 1. Service Introduction

*SHAREit Pay Payment Service provides merchants with three forms of integration, including integration of Android SDK Payment, integration of standard API Payment and integration of SHAREit Pay app built-in cashier desk. Payment services support a variety of payment methods including electronic wallet, credit card, debit card, UPI, online banking and offline collection.*

> Business Process

1.1 Users select and buy commodities from merchants, and confirm purchase;

1.2 Through SDK or API, merchants initiate collection requests to SHAREit Pay, and obtain the SHAREit Pay Cashier Desk which can be opened in their own application, will be shown to users;

1.3 According to the guide of the cashier desk page, users select payment methods to complete the payment;

1.4 SHAREit Pay notifies merchants based on actual payment results:
+ Cashier desk page jumps to the front desk callback address designated by merchant;
+ When server is informed of the final payment state, it asynchronously pushes the payment result of the order to the callback URL designated by merchant;

1.5 Merchants also can call the order inquiry interface by their own to inquire order details;

1.6 If a merchant needs to initiate a refund on a successfully paid collection order, he or she can invoke the refund request interface to initiate the application; the result of the refund order can be known through the order inquiry interface or asynchronous result callback.

<a name="android_sdk_payment_link"></a>
## 2. Android SDK Checkout

*By integrating this SDK, merchants can open the checkout page directly in their Android applications.*

### 2.1 Integration Steps

1. Get the token necessary to call the SDK checkout

2. Call the SDK checkout page for users to pay

3. Receive a preliminary notice and process the order based on the payment result

![SDK Payment Transaction - Time Sequence Chart](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-23/5e788a9d5887a.png)



### 2.2 Call SDK Cashier System

#### 2.2.1 Set SDK connection environment

SDK connection environment can be set via the function below.

<table><tr><thead><td>Environment</td><td>Setting</td></thead></tr><tr><td>TestEnv</td><td>SHAREitSDK.SHAREitSDK("Test")</td></tr><tr><td>ProdEnv</td><td>SHAREitSDK.SHAREitSDK("Prod")</td></tr></table>

#### 2.2.2 Set MerchantParamBean with passed parameter

refer to <a href="#sdk_param_link">【Method Parameters】</a></font>for parameter description.

```java
MerchantParamBean.Builder builder = MerchantParamBean.Builder()
        .setToken("123456") //Required
        .setBizType("STANDARD") //Required
        .setMerchantId("SP4189603") //Required
        .setOrderId("1535433516149") //Required
        .setTotalAmount("100") //Required
        .setCurrency("INR") //Required
        .setCountryCode("IN") //Required
        .setUserId("123456789") //Required
        .setSubject("iPhone 16G") //Required
        .setDescription("") //Optional
        .setReference("item157") //Optional
        .setCallbackUrl("http://***.com/callback") //Optional
        .setLanguage("en") //Optional
        .setPaymentDetail("") //Optional
        .setUserDetail("") //Optional
        .setShowResult(MerchantParamBean.PAY_RESULT_TYPE_SDK) //Optional
        .setExpireTime(1800); //Optional

MerchantParamBean merchantParam = builder.build();
```

#### 2.2.3 Call SPPayService.startPayActivity to wake up cashier system.


```java
SHAREitSDK.SHAREitSDK shareitSDK= new SHAREitSDK.SHAREitSDK ();
shareitSDK.startPayActivity(this, merchantParam, new SHAREitSDK.PayResultListener((int code, string orderId, string message, string reference) =>
 {
        string result = "code=" + code + " orderId=" + orderId + " message=" + message + " reference=" + reference;
            Debug.Log(TAG + " startPayActivity result " + result);
            if (payCode == 10000)
                Debug.Log(TAG + " Payment success");
            else if (payCode == 10001)
                Debug.Log(TAG + " Payment pending");
            else
                Debug.Log(TAG + " Payment failed");

            showDialog(result);
});

```
*For latest use, please refer to SUnitUnityDemo (provided by SHAREit with SDK together).*

#### 2.2.4 SDK Function Callback

After the payment is completed, SDK will callback App by executing function onResult(int code, String orderId, String message, String reference) of interface SPPayCallback. <font size="2">Please refer to<a href="#sdk_callback_param_link">【Asynchronous call-back descriptions on payment results】</a></font>.


<a name="sdk_param_link"></a>
### 2.3 SDK Payment Order Parameters

> Request and Response data format: application/json

#### 2.3.1 Method Parameters


<table><tr><thead><td style="min-width: 140px">Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>token</td><td>String</td><td>Yes</td><td></td><td>Merchant server gets from payment server. Refer to <font size="2"><a href="#get_token_link">【Request Token】</a></font> for detail.</td><td>123456</td></tr><tr><td>bizType</td><td>String</td><td>Yes</td><td>20</td><td>Corresponding to the authorized payment service, you can consult business. Such as: STANDARD, IN_CB.</td><td>STANDARD</td></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>30</td><td>Merchant id assigned by SHAREit</td><td>SP4189603</td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>64</td><td>Merchant order id, only includes letters, numbers, underscores. Different for each payment order</td><td>1535433516149</td></tr><tr><td>totalAmount</td><td>String</td><td>Yes</td><td>10</td><td>Payment amount. Two decimals within range [1, 100000000]. Note: Decimal part is not supported in Indonesia. </td><td>100.05</td></tr><tr><td>currency</td><td>String</td><td>Yes</td><td>3</td><td>Currency code in capital alphabet. Refer to <font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font></td><td>INR</td></tr><tr><td>countryCode</td><td>String</td><td>Yes</td><td></td><td>Country code in capital alphabet.  Refer to <font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font></td><td></td></tr><tr><td>userId</td><td>String</td><td>Yes</td><td>50</td><td>User ID defined by merchant</td><td>123456789</td></tr><tr><td>subject</td><td>String</td><td>Yes</td><td>256</td><td>Subject of order, which will be shown on cashier system. Suggest to assign goods title.</td><td>iPhone 16G</td></tr><tr><td>description</td><td>String</td><td>No</td><td>256</td><td>Additional description of order</td><td></td></tr><tr><td>reference</td><td>String</td><td>No</td><td>512</td><td>Can be customized by merchants, feedback this field in the callback.</td><td>Item157</td></tr><tr><td>callbackUrl</td><td>String</td><td>No</td><td>256</td><td>Back-end callback URL for trade result</td><td>http://***.com/callback</td></tr><tr><td>language</td><td>String</td><td>No</td><td></td><td>Language setting for cashier system. Lower case with “en” as the default value. Refer to Refer to <font size="2"><a href="#country_code_link">【Language code】</a></font> for detail.</td><td>en, hi,fil</td></tr><tr><td>+ paymentDetail</td><td>String</td><td>No</td><td>256</td><td>Payment information, the content is a JSON format string. </td><td> { "paymentType": "00" }</td></tr><tr><td>└ paymentType</td><td>String</td><td>No</td><td>20</td><td>Payment method code. Available when bizType = IN_CB. For more information, please contact the business staff.</td><td>"00"</td></tr><tr><td>+ userDetail</td><td>String</td><td>No</td><td>512</td><td>User information, the content is a JSON format string, the specific content contains the following fields.</td><td>{"name":"CustName","email":"com@iup","phoneNumber":"50000000","districtCode":"965"}</td></tr><tr><td>└ name</td><td>String</td><td>No</td><td></td><td>Payer name</td><td></td></tr><tr><td>└ email</td><td>String</td><td>No</td><td>32</td><td>Payer email address</td><td>xxx@gmail.com</td></tr><tr><td>└ phoneNumber</td><td>String</td><td>No</td><td>15</td><td>Payer mobile no. It will be used as the default choice for any payment channel which requires mobile no field</td><td>9101234123 </td></tr><tr><td>└ districtCode</td><td>String</td><td>No</td><td></td><td>The international area code of the payer's mobile.</td><td></td></tr><tr><td>└ citizenIdNo</td><td>String</td><td>No</td><td>10</td><td>When bizType is IN_CB, this field is the payer's identification number. In India: 10-digit Pan card number (ie Indian permanent tax account number)</td><td>EBZPV8569H</td></tr><tr><td>└ deviceId</td><td>String</td><td>No</td><td></td><td>Payer device identify</td><td></td></tr><tr><td>└ ip</td><td>String</td><td>No</td><td></td><td>Payer device IP address</td><td>127.0.0.1</td></tr><tr><td>showResult</td><td>String</td><td>No</td><td>1</td><td>Define whether to show SHAREit Pay result page.
0 = no; 1 = yes. Value ‘1’ by default.</td><td>1</td></tr><tr><td>expireTime</td><td>long</td><td>No</td><td></td><td>Only available when bizType=STANDARD. Define the payment duration in seconds, which is only available in India. If the order has not been completed within the duration, it will be closed. Range up to 72 hours. The default duration is 30 minutes（1800 seconds）.</td><td>600</td></tr></table>

<a name="sdk_callback_param_link"></a>
#### 2.3.2 Callback Parameters

<table><tr><thead><td>Parameter</td><td>Type</td><td>Description</td><td>Sample</td></thead></tr><tr><td>code</td><td>int</td><td>Status code(10000 means “Transaction Success”; 10001 means “Transaction in Process”; Other values indicate “Request Error or Transaction Failure”. Refer to <font size="2"><a href="#error_code_link">【Status Code】</a></font>)</td><td>1000</td></tr><tr><td>message</td><td>String</td><td>Success or failure description</td><td>Success</td></tr><tr><td>orderId</td><td>String</td><td>Merchant order id</td><td>1535433516149</td></tr><tr><td>extra</td><td>String</td><td>Parameters from merchant, same with extra in the order request</td><td></td></tr></table>

*<font color="red" size="2">Code with value 10001 means “Pay in Process”, which means that the final status of the order is unknown. Merchants can learn about the order results by waiting for an asynchronous callback from the SHAREit Pay server, or by actively invoking the result query service. When the order jumps to the "success" or "failure" final state, the asynchronous callback service will actively notify the merchant.</font>*

<a name="sdk_product_code_link"></a>
#### 2.3.3 Product code

<table><tr><thead><td>bizType</td><td>Service authority name</td></thead></tr><tr><td>STANDARD<sup><font size="1" color="red">①</font></sup></td><td>Standard payment</td></tr><tr><td>IN_CB</td><td>India Cross-border payment</td></tr></table>

*<font color="red" size="2">Note: ① Applicable to local collections in India and collections in other countries.</font>*

<table><tr><thead><td>paymentType<sup><font size="1" color="red">①</font></sup></td><td>Payment method name</td></thead></tr><tr><td>00</td><td>UPI</td></tr><tr><td>05</td><td>Paytm</td></tr><tr><td>03</td><td>Net Banking</td></tr></table>

*<font color="red" size="2">Note: ① paymentType is only available when bizType = IN_CB.</font>*

<a name="error_code_link"></a>
#### 2.3.4 Status code
<table><tr><thead><td>Code</td><td>Description</td></thead><tr><td>10000</td><td>Transaction success</td></tr><tr><td>10001</td><td>Transaction process</td></tr><tr><td>10002</td><td>Transaction failed</td></tr><tr><td>10003</td><td>Unknown error</td></tr><tr><td>10009</td><td>User cancelled</td></tr></table>

### 2.4 Related Services

In addition to integrating the above SDK, merchants are advised to pay attention to the following services in order to provide more complete collection services to your users

[1. Notification Callback Interface](#notify_callback_link "Notification Callback Interface")</font>

[2. Refund Request Interface](#refund_request_link "Refund Request Interface")

[3. Request Query Interface](#result_query_link "Request Query Interface")

<a name="refund_request_link"></a>
## 3. Refund Request

*All payment methods in India support refund while payment methods in other countries do not support at present.*

> Request and Response data format: application/json

### 3.1 Parameters of Request Refund

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>30</td><td>Merchant ID assigned by SHAREit Pay</td><td>SP4189603</td></tr><tr><td>bizType</td><td>String</td><td>Yes</td><td>30</td><td>Business type. Value “refundApply” needs be passed here</td><td>refundApply</td></tr><tr><td>version</td><td>String</td><td>Yes</td><td>5</td><td>API version, currently always pass “2.1”</td><td>2.1</td></tr><tr><td>refundId</td><td>String</td><td>Yes</td><td>64</td><td>Refund request id</td><td>20181112112606266846</td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>64</td><td>Original merchant order id</td><td>1535433516149</td></tr><tr><td>amount</td><td>String</td><td>Yes</td><td>64</td><td>Refund amount, must equals to original payment amount. Currently partial refund is not supported.</td><td>1000</td></tr><tr><td>currency</td><td>String</td><td>Yes</td><td>3</td><td>Currency code in capital alphabet. Refer to <font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font>(currently only India supports refund)</td><td>INR</td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>64</td><td>MD5 algorithm by java, refer to <font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td> <td>Signature</td></tr><tr><td>callbackUrl</td><td>String</td><td>No</td><td>256</td><td>Refund result callback URL</td><td>https://***.com/revMsg</td></tr><tr><td>comment</td><td>String</td><td>No</td><td>256</td><td>Refund comments</td><td>Sales return</td></tr></table>

> Request Parameters：

```json
{
    "merchantId" : "SP4189603",
    "bizType" : "refundApply",
    "version" : "2.1",
    "refundId" : "20181112112606266846",
    "orderId" : "1535433516149",
    "amount" : "1000",
    "currency": "INR",
    "sign": "347453016A8C448A7E9449F8D7CE3A51",
    "callbackUrl" : "https://***.com/revMsg",
    "comment" : "Sales return"
}
```

### 3.2 Parameters of Response Refund

<table><tr><thead><td>Parameter </td><td>Type</td><td>Required</td><td>Max.length</td><td>Description </td><td>Sample </td></thead></tr><tr><td>bizCode</td><td>String</td><td>Yes</td><td>10</td><td>Response code</td><td>0000</td></tr><tr><td>data</td><td>Object</td><td>Yes</td><td></td><td>Response body,refer to the below【data parameters】</td><td></td></tr><tr><td>message</td><td>String</td><td>No</td><td>256</td><td>Response description, interface error prompt</td><td>success</td></tr></table>

**data参数**

<table><tr><thead><td>Parameter </td><td>Type</td><td>Required</td><td>Max.length</td><td>Description </td><td>Sample </td></thead></tr><tr><td>refundId</td><td>String</td><td>Yes</td><td>64</td><td>Merchant refund request serial number</td><td>20181112112606266846</td></tr><tr><td>tradeNo</td><td>String</td><td>Yes</td><td>64</td><td>The shareit-pay original Platform Order ID</td><td>REFTRADE20190415060401022956957 </td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>64</td><td>The original Merchant Order ID</td><td>1535433516149 </td></tr><tr><td>refundAmount</td><td>Number</td><td>Yes</td><td>12</td><td>Actual refund amount</td><td>1000</td></tr><tr><td>currency</td><td>String</td><td>Yes</td><td>64</td><td>For Currency Code, capital letters,<font size="2">see<a href="#country_code_link">【Country & Region Codes】</a></font>(currently only India supports refund)</td><td>INR </td></tr><tr><td>errorCode</td><td>String</td><td>No</td><td>64</td><td>Refund error code</td><td> </td></tr><tr><td>errorMsg</td><td>String</td><td>No</td><td>256</td><td>Refund error result</td><td> </td></tr></table>

> Response parameters:

```json
{
    "bizCode" : "0000", // Indicates the request is received successfully
    "message" : "success",
    "displayMsg" : "success",
    "data": {
          "refundId" : "20181112112606266846",
          "tradeNo" : "REFTRADE20190415060401022956957",
          "orderId" : "1535433516149",
          "refundAmount" : 1000,
          "currency": "INR",
          "errorCode" : "",
          "errorMsg" : ""
    }
}
```

*<font color="red" size='2'>Note：
1.Subject to channel constraints, the refund status is only for querying whether the acceptance is successful, and it does not support querying the actual status of refund processing for the time being. However, various channels generally follow the following rules to process refunds: After the refund request is successfully accepted, the funds will be returned to the bank card or account used by the user within 5-21 days.
2.The merchant can answer the user according to the above caliber. If the user-side refund is not processed within the valid time, please contact SHAREit Pay for after-sales support.</font>*

<a name="notify_callback_link"></a>
## 4 Notification Callback

*After the payment is completed, SHAREit will send the relevant payment results to the merchant in the form of data streams. The merchant needs to receive and process them, and responds according to the document specifications.*

### 4.1 Notification Specification

1.1 The same notification may be sent to the merchant system several times. The merchant system must be able to handle duplicate notifications correctly.

1.2 When backend notification interaction occurs, if SHAREit Pay receives the merchant response does not conform to the specifications or exceeds the time limit, SHAREit Pay will determine the failure of the notification and re-send the notification until it succeeds (in the case of unsuccessful notification, SHAREit Pay will issue multiple notifications with a frequency of 10s/20s/30s/60s/120s-a total of 6 times), but SHAREit Pay cannot guarantee that these notifications will eventually be successful.

1.3 In case the order status is unknown or SHAREit Pay payment result notification has not been received, it is suggested that merchants active call the【Payment Result Query】of SHAREit Pay to confirm the order status.

*<font color=red size=2>Notice:
1.The merchant system needs to verify the content of the payment result notification by signature, and check whether the returned order amount is consistent with the merchant’s order amount, so as to prevent data leakage from causing "false notification" and causing financial losses.
2.When receive a notification for processing, we should first check the status of the corresponding business data to determine whether the notification has been processed, keep processing if it has not been processed, or return a successful result directly if it has been processed. Before checking and processing the status of business data, data lock should be used for concurrency control to avoid data confusion caused by function reentry.</font>*


### 4.2 Asynchronous call-back descriptions on payment results

> Request and Response data format: application/json

#### 4.2.1 Asynchronous notification parameter descriptions


<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Description</td></thead></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>Merchant ID assigned by SHAREit Pay</td></tr><tr><td>tradeOrderNo</td><td>String</td><td>Yes</td><td>Trade order number defined by SHAREit Pay</td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>Original merchant order id</td></tr><tr><td>status</td><td>Number</td><td>Yes</td><td>1 - Success; 2 - Failure</td></tr><tr><td>countryCode</td><td>String</td><td>Yes</td><td>Country code, refer to <font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font></td></tr><tr><td>totalAmount</td><td>string</td><td>Yes</td><td>Transaction amount transferred from merchant</td></tr><tr><td>currency</td><td>string</td><td>Yes</td><td>The transaction currency introduced by the merchant is US dollars in the US dollar receipt scenario</td></tr><tr><td>payAmount</td><td>string</td><td>Yes</td><td>Payment amount actually paid for the user</td></tr><tr><td>payCurrency</td><td>string</td><td>Yes</td><td>Currency actually paid for the user</td></tr><tr><td>exchangeRate</td><td>string</td><td>Yes</td><td>Exchange rate used to convert transaction amount to payment amount</td></tr><tr><td>errorCode</td><td>String</td><td>Yes</td><td>Error code for payment failure. Empty string if payment success. </td></tr><tr><td>errorMsg</td><td>String</td><td>Yes</td><td>Error message for payment failure. Empty string if payment success.</td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>Signature, refer to <font size="2"><a href="https://docs.shareitpay.in/#/12?page_id=83">【MD5 signature】</a></font></td></tr></table>

#### 4.2.2 merchant platform returned results

After receiving the SHAREit Pay payment result notification, please follow the requirements and return the parameters to SHAREit Pay according to the following example:
<table><tr><thead><td>Parameter name</td><td>Parameter type</td><td>Required or not</td><td>Parameter Description</td><td>Sample value</td></thead></tr><tr><td>result_code</td><td>Number</td><td>Yes</td><td>result code</td><td>200</td></tr><tr><td>message</td><td>String</td><td>Yes</td><td>result message</td><td>SUCCESS</td></tr></table>

#### 4.2.3 Example

> 1.Asynchronous Notification Content Example:

```json
{
   "merchantId" : "SP4189603",
   "tradeOrderNo" : "TRADE20190415060455960905821",
   "orderId" : "1535433516149 ",
   "status" : 2,
   "countryCode" : "IN",
   "totalAmount": "1",
   "currency": "USD",
   "payAmount": "78",
   "payCurrency": "INR",
   "exchangeRate": "78",
   "errorCode" : "9999",
   "errorMsg" : "Execute exception",
   "sign" : "246b49c12eaa96407a7be96d80f10f29 "
}
```
>2.Merchant Server Response Example:

```json
{
    "result_code" : 200,
    "message" : "SUCCESS"
}

```

### 4.3 Asynchronous call-back descriptions on refund results

> Request and Response data format: application/json

#### 4.3.1 Parameters of asynchronous notification

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Description</td></thead></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>Merchant id assigned by SHAREit Pay</td></tr><tr><td>refundId</td><td>String</td><td>Yes</td><td>Merchant refund id</td></tr><tr><td>tradeNo</td><td>String</td><td>Yes</td><td>Original SHAREit Pay trade order number</td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>Original merchant order id</td></tr><tr><td>refundAmount</td><td>String</td><td>Yes</td><td>Refund amount</td></tr><tr><td>currency</td><td>String</td><td>Yes</td><td>Currency code in capital alphabet. Refer to <font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font></td></tr><tr><td>status</td><td>String</td><td>Yes</td><td>Refund status: "1" - success, "2" - failure</td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>Signature, refer to <font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td></tr><tr><td>errorCode</td><td>String</td><td>No</td><td>Error code for failed refund, and will be empty string if refund success</td></tr><tr><td>errorMsg</td><td>String</td><td>No</td><td>Error message for failed refund, and will be empty string if refund success</td></tr></table>

#### 4.3.2 merchant platform returned results

After receiving the SHAREit Pay payment result notification, please follow the requirements and return the parameters to SHAREit Pay according to the following example:
<table><tr><thead><td>Parameter name</td><td>Parameter type</td><td>Required or not</td><td>Parameter Description</td><td>Sample value</td></thead></tr><tr><td>result_code</td><td>Number</td><td>Yes</td><td>result code</td><td>200</td></tr><tr><td>message</td><td>String</td><td>Yes</td><td>result message</td><td>SUCCESS</td></tr></table>

#### 4.3.3 Sample

> Asynchronous Notification Content Example:

```json
{
    "merchantId" : "SP4189603",
    "refundId" : "20181112112606266846",
    "tradeNo" : "REFTRADE20190415060401022956957",
    "orderId" : "1535433516149",
    "refundAmount" : "1000",
    "currency": "INR",
    "status" : "1",
    "errorCode" : "",
    "errorMsg" : "",
    "sign" : "055e10f63af852bdac8fa174c65f2f8a"
}

```

> Merchant Server Response Example:

```json
{
    "result_code" : 200,
    "message" : "SUCCESS"
}

```

<a name="result_query_link"></a>
## 5. Result Query

### 5.1 Payment Result Query

> Request and Response data format: application/json

#### 5.1.1 Parameters of Query Interface

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>30</td><td>Merchant ID assigned by SHAREit Pay</td><td>SP4189603</td></tr><tr><td>bizType</td><td>String</td><td>Yes</td><td>30</td><td>Business type. Value “payTransQry” needs to be passed here</td><td>payTransQry</td></tr><tr><td>version</td><td>String</td><td>Yes</td><td>5</td><td>API version, currently always pass “2.3”</td><td>2.3</td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>64</td><td>Merchant order id</td><td>1543911807566</td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>64</td><td>MD5 algorithm by java, refer to <font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td><td>6501C667567BE1E42950BDDF259FD7E7</td></tr></table>

> Request Parameters：

```json
{
    "bizType ": "payTransQuery",
    "merchantId": "SP4189603",
    "orderId": "1543911807566",
    "version": "2.3",
    "sign": "6501C667567BE1E42950BDDF259FD7E7"
}
```

#### 5.1.2 Response Parameters

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>bizCode</td><td>String</td><td>Yes</td><td>10</td><td>Response code</td><td>0000</td></tr><tr><td>data</td><td>Object</td><td>Yes</td><td></td><td>Response body，refer to the below【data parameters】</td><td></td></tr></table>

**data parameters**

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>tradeNo</td><td>String</td><td>Yes</td><td>64</td><td>shareit-pay platform order number</td><td>TRADE20181204081243021279830 </td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>64</td><td>Merchant order number</td><td>1543911807566 </td></tr><tr><td>status</td><td>Number</td><td>Yes</td><td>2</td><td>The order status：0-Pending，1-Success，2-Failed; This parameter shows the current order status. The existing order status will be returned when the request is repeated.</td><td>0</td></tr><tr><td>totalAmount</td><td>String</td><td>Yes</td><td>12</td><td>Transaction amount transferred from merchant，value range：[1, 100000000]，two decimal places at most. Note: small amount is not supported in Indonesia.</td><td>1</td></tr><tr><td>currency</td><td>String</td><td>Yes</td><td>3</td><td>Transaction currency transferred from merchant, in capital letters，<font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font></td><td>USD </td></tr><tr><td>payAmount</td><td>string</td><td>Yes</td><td>12</td><td>Payment amount actually paid for the user</td><td>78</td></tr><tr><td>payCurrency</td><td>string</td><td>Yes</td><td>3</td><td>Transaction currency transferred from merchant, in capital letters，<font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font></td><td>INR</td></tr><tr><td>exchangeRate</td><td>string</td><td>Yes</td><td>16</td><td>Exchange rate used to convert transaction amount to payment amount</td><td>78</td></tr><tr><td>errorCode</td><td>String</td><td>Yes</td><td>64</td><td>Error code for payment failure. Empty string if payment success.</td><td>9999</td></tr><tr><td>errorMsg</td><td>String</td><td>Yes</td><td>256</td><td>Error message for payment failure. Empty string if payment success.</td><td>Execute exception </td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>64</td><td>For the MD5 character string signature, see <font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td><td>DB73C116DE2F220A68BB96542885E171</td></tr></table>

> Response:

```json
{
    "data": {
		"tradeNo": "TRADE20181204081243021279830",
		"orderId": "1543911807566",
		"status": 1, // 0: In Process; 1: Pay Success; 2: Pay Failure
		"totalAmount": "1",
		"currency": "USD",
		"payAmount": "78",
		"payCurrency": "INR",
		"exchangeRate": "78",
		"errorCode": “”,
		"errorMsg": “”,
		"sign": "9232368D2EE8E9D1B54D9E765A585126"
    },
    "bizCode": "0000"
}
```

### 5.2 Refund Result Query

> Request and Response data format: application/json

#### 5.2.1 Parameters of Request Refund

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>merchantId</td><td>String</td><td>Yes</td><td>30</td><td>Merchant ID assigned by SHAREit Pay</td><td>SP4189603</td></tr><tr><td>bizType</td><td>String</td><td>Yes</td><td>30</td><td>Business type. Value “refundQuery” needs be passed here</td><td>refundQuery</td></tr><tr><td>version</td><td>String</td><td>Yes</td><td>5</td><td>API version, currently always pass “2.1”</td><td>2.1</td></tr><tr><td>refundId</td><td>String</td><td>Yes</td><td>64</td><td>Refund request id</td><td>20181112112606266846</td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>64</td><td>MD5 algorithm by java, refer to <font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td><td>2CE83FA767609D7B19136132F733BF0B</td></tr></table>

> Request Parameters：

 ```json
{
    "merchantId" : "SP4189603"
    "version" : "2.1"
    "bizType" : "refundQuery"
    "refundId" : "20181112112606266846"
    "sign" : "2CE83FA767609D7B19136132F733BF0B"
}
```

#### 5.2.2 Response Parameters

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>bizCode</td><td>String</td><td>Yes</td><td>10</td><td>Response code</td><td>0000</td></tr><tr><td>message</td><td>String</td><td>No</td><td>256</td><td>Response message</td><td>success</td></tr><tr><td>data</td><td>Object</td><td>Yes</td><td></td><td>Response body，refer to the below【data parameters】</td><td></td></tr></table>

**data parameters**

<table><tr><thead><td>Parameter</td><td>Type</td><td>Required</td><td>Max Length</td><td>Description</td><td>Sample</td></thead></tr><tr><td>refundId</td><td>String</td><td>Yes</td><td>64</td><td>Merchant refund request serial number</td><td>20181112112606266846 </td></tr><tr><td>tradeNo</td><td>String</td><td>Yes</td><td>64</td><td>shareit-pay platform order number</td><td>TRADE20181204081243021279830 </td></tr><tr><td>orderId</td><td>String</td><td>Yes</td><td>64</td><td>Merchant order number</td><td>1543911807566 </td></tr><tr><td>refundAmount</td><td>String</td><td>Yes</td><td>12</td><td>Refund order amount，value range：[1, 100000000]，two decimal places at most. Note: small amount is not supported in Indonesia.</td><td>1000</td></tr><tr><td>currency</td><td>String</td><td>Yes</td><td>3</td><td>For Currency Code, capital letters, see <font size="2"><a href="#country_code_link">【Country & Region Codes】</a></font><br/>Must be consistent with countryCode, such as: Indian 'IN' corresponds to Indian Rupee 'INR'</td><td>INR</td></tr><tr><td>status</td><td>Number</td><td>Yes</td><td>2</td><td>The refund order status：0-Pending，1-Success，2-Failed; This parameter shows the current refund order status.</td><td>0</td></tr><tr><td>sign</td><td>String</td><td>Yes</td><td>64</td><td>For the MD5 character string signature, see <font size="2"><a href="#sign_method_link">【MD5 signature】</a></font></td><td>DB73C116DE2F220A68BB96542885E171</td></tr><tr><td>errorCode</td><td>String</td><td>Yes</td><td>64</td><td>Error code for failed refund, and will be empty string if refund success</td><td>9999</td></tr><tr><td>errorMsg</td><td>String</td><td>Yes</td><td>256</td><td>Error message for failed refund, and will be empty string if refund success</td><td>Execute exception </td></tr></table>

> Response:

```json
    {
    "bizCode" : "0000",
    "message" : "success",
    "displayMsg" : "success",
    "data" :  {
        "refundId" : "20181112112606266846",
        "tradeNo" : "REFTRADE20190415060401022956957",
        "orderId" : "1535433516149",
        "refundAmount" : "1000",
        "currency" : "INR",
        "status" : 1, // 0: In Process; 1: Refund Success; 2: Refund Failure
        "errorCode" : "",
        "errorMsg" : "",
        }
    }
```
*<font color="red" size="2">Notes:
1.Restricted by the channel, the refund status is only used to check whether the acceptance is successful, and the actual status of refund processing is not supported yet. However, all channels generally follow the following rules in dealing with refunds: after the refund request is successfully accepted, the funds will be returned to the bank card or account used by the user for payment within 5-21 days.
2.The merchant can respond to the user in accordance with the above rules. If the user-side refund is not processed within the valid period, SHAREit Pay can be contacted for after-sales support.</font>*

# appendix

<a name="country_code_link"></a>
## 1. Country, Currency & Language Code

### 1.1 Country & Region Codes

| Country/RegionName  |  Country/RegionCode | CurrencyCode  | LanguageCode  |
| ------------ | ------------ | ------------ | ------------ |
| India  | IN  |  INR, USD | hi, en, kn, ml, pa, ta, te, mr  |
| Indonesia  | ID  | IDR, USD  | in, en, zh  |
| Malaysia  | MY  | MYR, USD  | mys, en, zh  |
| Philippines  | PH  | PHP, USD  | fil, en  |
| UAE  | AE  | AED , USD | en  |
| Bahrain  | BH  | BHD, USD  | en  |
| Egypt | EG | EGP, USD  | en  |
| Jordan  | JO  | USD  | en  |
| Kuwait  | KW | KWD, USD  | en  |
| Lebanon  | LB  | USD  | en  |
| Oman  | OM  | OMR, USD  | en  |
| Qatar  | QA  | QAR, USD  | en  |
| Saudi Arabia | SA  | SAR, USD  | en  |
| Thailand | TH  | THB，USD  | en  |
| Brazil | BR  | BRL，USD  | pt，en  |
| Chile | CL  | CLP，USD  | es，en  |
| Columbia | CO  | COP，USD  | es，en  |
| Mexico | MX  | MXN，USD  | es，en  |
| Peru | PE | PEN，USD  | es，en  |
| Paraguay | PY  | PYG，USD  | es，en  |
| Uruguay | UY  | UYU，USD  | es，en  |



*<font color="red" size="2">Notice:
1、Country and Currency are strongly corresponding, and do not meet the corresponding relationship in the table .
2、The merchant can only request countries that have opened contract authority effectively .</font>*

### 1.2 Language code

|  Code | Scope  | Language  |
| ------------ | ------------ | ------------ |
| en  |  All | English  |
| hi  | India  | Hindi  |
| mr  | India  | Marathi  |
| kn  | India  | Kannada  |
| ml  | India  | Malayalam  |
| pa  | India  | Punjabi  |
| ta  | India  | Tamil  |
| te  | India  | Telugu  |
| in  | Indonesia  | Bahasa Indonesia  |
| fil | Philippines  | Tagalog  |
| mys | Malaysia  | Malay  |
| zh  | Malaysia  | Chinese  |
| pt  | Latin America  | Portuguese  |
| es  | Latin America  | Spanish  |


## 2. Payment Amount Limit Info


### 2.1 India

<table><tr><thead><td colspan="4">Supported Payment Type</td><td colspan="5">Payment Amount Note</td></thead></tr><tr><thead><td>Category</td><td>Payment Type</td><td width="70">Icon</td><td>Timeout</td><td>Minimal Amount</td><td>Maximal Amount</td><td>Other Limitation</td><td>Service Charge</td></thead></tr><tr><td rowspan="5">E-Wallet</td><td>Paytm Wallet</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e772d1d23a49.png"/></td><td rowspan="10">Customized, default 30 min, 72 hours Max</td><td rowspan="10">INR 1</td><td rowspan="10">N/A</td><td>General KYC User Min:Rs1/Txn; Max:Rs10,000/Txn,Rs10,000/Month Fully KYC User Min:Rs1/Txn; Max:Rs10,000/Txn,Infinity/month</td><td rowspan="10">N/A</td></tr><tr><td>PhonePe</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e772d28a9e72.png"/></td><td rowspan="4">Min:Rs1/Txn Max:Rs100,000/Txn Frequency:10Txns/day</td></tr><tr><td>Amazon Pay</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e772cdf7c1e9.png"/></td></tr><tr><td>Free Charge</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e772ce3c3133.png"/></td></tr><tr><td>Airtel Money</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e772cd94a620.png"/></td></tr><tr><td rowspan="2">Bank Card</td><td>Debit Card</td><td rowspan="2">N/A</td><td rowspan="5">Min:Rs1/Txn Max: Set by issuing bank Freq:Set by issuing bank</td></tr><tr><td>Credit Card</td></tr><tr><td>Net Banking</td><td>Net Banking</td><td>N/A</td></tr><tr><td rowspan="2">UPI</td><td>UPI Collect</td><td rowspan="2">N/A</td></tr><tr><td>UPI Intent</td></tr></table>

### 2.2 Indonesia

<table><tr><thead><td colspan="4">Supported Payment Type</td><td colspan="5">Payment Amount Note</td></thead></tr><tr><thead><td>Category</td><td>Payment Type</td><td width="70">Icon</td><td>Timeout</td><td>Minimal Amount</td><td>Maximal Amount</td><td>Other Limitation</td><td>Service Charge</td></thead></tr><tr><td rowspan="4">Carrier Billing</td><td>Indosat</td><td rowspan="4">N/A</td><td>16 min</td><td>Rp 1.000</td><td>Rp 1,100,000</td><td><font size="2">Fixed the detail: <a href="https://drive.google.com/file/d/0BxgGMosjdgXEVFZ4UkplWEp2Y3M/view">Click to check details</a></font>；Rp 3,000,000/day</td><td>N/A</td></tr><tr><td>Telkomsel</td><td>16 min</td><td>Rp 500</td><td>Rp 500,000</td><td>Mobile Content:1.000, 2.000, 3.000, 4.000, 5.000, 10.000, 12.500, 15.000, 20.000, 30.000, 35.000, 50.000, 60.000, 75.000, 100.000, 113.000, 150.000, 200.000, 250.000, 300.000, 330.000, 350.000, 400.000, 410.000, 500.000</td><td>10% Service Fee</td></tr><tr><td>XL</td><td>16 min</td><td>Rp 1,000</td><td>Rp 1,000,000</td><td>Rp 100,000/month (only applies to postpaid users)，Rp 3,000,000/day</td><td>N/A</td></tr><tr><td>Tri Indonesia</td><td>16 min</td><td>Rp 500</td><td>Rp 1,300,000</td><td>N/A</td><td>N/A</td></tr><tr><td rowspan="3">Convenience Store</td><td>Alfamart</td><td rowspan="3">N/A</td><td>26 hours</td><td>Rp 50,000</td><td>Rp 2,000,000</td><td>Rp 10,000,000/day</td><td>N/A</td></tr><tr><td>Indomaret</td><td>26 hours</td><td>Rp 40,000</td><td>Rp 5,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>True Money Agent Network</td><td>26 hours</td><td>Rp 1</td><td>Rp. 10,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td rowspan="5">E-Wallet</td><td>Doku</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e773284db639.png"/></td><td>1.5 hours</td><td>Rp 1</td><td>Rp 5,000,000</td><td>Rp 20,000,000/month</td><td>N/A</td></tr><tr><td>Go-Pay</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e77328864a67.png"/></td><td>3 hours</td><td>Rp 1000</td><td>Rp 10,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>DANA</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e77327d4f6c2.png"/></td><td>48 hours</td><td>Rp. 1</td><td>Rp. 10,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>LinkAja</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e77328c951f0.png"/></td><td>48 hours</td><td>Rp. 1</td><td>Rp. 10,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>OVO</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e773292cb705.png"/></td><td>30 min</td><td>Rp. 1</td><td>Rp. 10,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>Bank Transfer</td><td>Bank Transfer</td><td>N/A</td><td>26 hours</td><td>Rp 50,000</td><td>Rp 10,000,000 - Rp 50,000,000，depending on the bank.</td><td>Rp 10,000,000 - Rp 50,000,000，depending on the bank.</td><td>Rp 0-7500, depending on banks, Rp 6500 is most common</td></tr></table>

### 2.3 Philippines

<table><tr><thead><td colspan="4">Supported Payment Type</td><td colspan="5">Payment Amount Note</td></thead></tr><tr><thead><td>Category</td><td>Payment Type</td><td width="70">Icon</td><td>Timeout</td><td>Minimal Amount</td><td>Maximal Amount</td><td>Other Limitation</td><td>Service Charge</td></thead></tr><tr><td rowspan="4">E-Wallet</td><td>GCash</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e7734be108fb.png"/></td><td>24 hours</td><td>PHP 1</td><td>PHP 10,000</td><td>N/A</td><td>PHP10 Service Fee</td></tr><tr><td>Grabpay</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e79a3fe507e4.png"/></td><td>24 hours</td><td>PHP 1</td><td>PHP 100,000</td><td>N/A</td><td>N/A</td></tr><tr><td>DragonPay Credit</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e79a46ba0c53.png"/></td><td>48 hours</td><td>PHP 1</td><td>PHP 1,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>Coins.ph</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e79a3cc6f8f2.png"/></td><td>24 hours</td><td>PHP 1</td><td>PHP 1,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td rowspan="10">Convenience Store</td><td>7-eleven PH</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e7734b5e861b.png"/></td><td>72 hours</td><td>PHP 50</td><td>PHP 200,000</td><td>N/A</td><td>N/A</td></tr><tr><td>Bayad Center</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e7734c8c3a0d.png"/></td><td>72 hours</td><td>PHP 50</td><td>PHP 200,000</td><td>N/A</td><td>N/A</td></tr><tr><td>Cebuana Lhuillier Bills Payment</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e799ed6cffd5.png"/></td><td>72 hours</td><td>PHP 10</td><td>PHP 1,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>EC Pay</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e799f1b2aaec.png"/></td><td>72 hours</td><td>PHP 50</td><td>PHP 1,000,000</td><td>N/A</td><td>N/A</td></tr><tr><td>Robinsons Dept Store</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-22/5e773534a0cc8.png"/></td><td>72 hours</td><td>PHP 50</td><td>PHP 200,000</td><td>N/A</td><td>N/A</td></tr><tr><td>LBC Bills Payment</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e799f845e435.png"/></td><td>72 hours</td><td>PHP 50</td><td>PHP 200,000</td><td>N/A</td><td>N/A</td></tr><tr><td>M. Lhuillier</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e799fa792cee.png"/></td><td>72 hours</td><td>PHP 180</td><td>PHP 1,000,000</td><td>N/A</td><td>PHP20 Service Fee</td></tr><tr><td>RuralNet</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e799fc87d52a.png"/></td><td>72 hours</td><td>PHP 20</td><td>PHP 100,000</td><td>N/A</td><td>N/A</td></tr><tr><td>SM Bill Payment</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e79a06cde2e6.png"/></td><td>72 hours</td><td>PHP 50</td><td>PHP 200,000</td><td>N/A</td><td>N/A</td></tr><tr><td>RD Pawnshop</td><td><img src="http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-24/5e79a0a66518b.png"/></td><td>72 hours</td><td>PHP 10</td><td>PHP 20,000</td><td>N/A</td><td>N/A</td></tr><tr><td rowspan="2">Bank Transfer</td><td>OTC Bank & ATM</td><td>N/A</td><td>72 hours</td><td>PHP 1</td><td>PHP 2,000,000</td><td>The amount varies slightly from bank to bank, the limit is usually between 1-1000000.</td><td>Some Banks charge fees, ranging from P10 to P50, most of which are P25</td></tr><tr><td>Online Bank</td><td>N/A</td><td>24 hours</td><td>PHP 1</td><td>PHP 10,000,000</td><td>The amount varies slightly from bank to bank, the limit is usually between 1-1000000.</td><td>Some Banks charge fees, ranging from P5-P15</td></tr><tr><td rowspan="2">Carrier Billing</td><td>Globe</td><td rowspan="2">N/A</td><td>16 min</td><td>PHP 10</td><td>PHP 2000</td><td>Only the following fixed amounts are supported: 10, 20, 50, 100, 200, 300, 400, 500, 1000, 2000</td><td>PHP 500/month (only applies to postpaid users)</td></tr><tr><td>Smart&Sun</td><td>16 min</td><td>PHP 10</td><td>PHP 2000</td><td>N/A</td><td>N/A</td></tr></table>

### 2.4 Malaysia

<table><tr><thead><td colspan="4">Supported Payment Type</td><td colspan="5">Payment Amount Note</td></thead></tr><tr><thead><td>Category</td><td>Payment Type</td><td width="70">Icon</td><td>Timeout</td><td>Minimal Amount</td><td>Maximal Amount</td><td>Other Limitation</td><td>Service Charge</td></thead></tr><tr><td>Carrier Billing</td><td>MYR 1</td><td>N/A</td><td>15 min</td><td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></table>

### 2.5 United Arab Emirates

<table><tr><thead><td colspan="4">Supported Payment Type</td><td colspan="5">Payment Amount Note</td></thead></tr><tr><thead><td>Category</td><td>Payment Type</td><td width="70">Icon</td><td>Timeout</td><td>Minimal Amount</td><td>Maximal Amount</td><td>Other Limitation</td><td>Service Charge</td></thead></tr><tr><td>Carrier Billing</td><td>Etisalat</td><td>N/A</td><td>16 min</td><td>AED 1</td><td>N/A</td><td>AED 40/day</td><td>N/A</td></tr></table>


## 3. Payment Response Code & Error Code

### 3.1 Payment response code

<table><tr><thead><td>Biz Code</td><td>Description</td><td>Message</td><td>Explain</td></thead></tr><tr><td>0000</td><td>Interface call succeeded</td><td>success</td><td>Interface call succeeded(Refer to the corresponding service return parameters for the calling result)</td></tr><tr><td rowspan="9">1000</td><td rowspan="9">Incorrect or illegal request parameters</td><td>bizType not support</td><td>The bizType passed in is incorrect</td></tr><tr><td>bizType is empty</td><td>Missing bizType parameter</td></tr><tr><td>merchant not exist</td><td>The merchant ID passed in is incorrect</td></tr><tr><td>merchantId is empty</td><td>Missing merchantId parameter</td></tr><tr><td>gateway authentication failure</td><td>Gateway authentication failed</td></tr><tr><td>version is empty</td><td>Missing version parameter</td></tr><tr><td>sign is empty</td><td>Missing sign parameter</td></tr><tr><td>parameters are empty</td><td>Missing request parameter field</td></tr><tr><td>request param format error</td><td>Request parameter data is not formatted correctly</td></tr><tr><td rowspan="4">2000</td><td rowspan="4">Interface call failed</td><td>system internal error</td><td>system internal error</td></tr><tr><td>your request is frequency</td><td>Request interface frequency is too high</td></tr><tr><td>system busy</td><td>System is busy</td></tr><tr><td>get credential fail</td><td>Certificate acquisition failed</td></tr><tr><td rowspan="6">3000</td><td rowspan="6"> Permission denied</td><td>token invalid</td><td>Bad access token</td></tr><tr><td>token check incorrect</td><td>Access token checking error</td></tr><tr><td>token is expired</td><td>The access token has expired</td></tr><tr><td>sign is incorrect</td><td>Incorrect signature</td></tr><tr><td>merchant key incorrect</td><td>Incorrect merchant key</td></tr><tr><td>merchant not sign contract</td><td>The merchant has not signed the contract</td></tr></table>


### 3.2 Payment error code

<table><tr><thead><td>Error Code</td><td>Description</td><td>Error Message</td></thead><tr><td>0003</td><td>Order not paid, cannot initiate refund</td><td>Unable to refund since the order unpaid</td></tr><tr><td>0004</td><td>Merchant order does not exist</td><td>Invalid orderID</td></tr><tr><td>0005</td><td>Refund application already exists</td><td>Refund order ID already existed</td></tr><tr><td>0007</td><td>The refund order does not exist</td><td>Invalid refund order ID</td></tr><tr><td>0008</td><td>No payment method is available</td><td>No payment method is available since not authorized.</td></tr><tr><td>0009</td><td>The merchant number does not exist or has no rights</td><td>No payment method is available since merchant is invalid</td></tr><tr><td>0017</td><td>Request parameter format error</td><td>Check parameters, something is not correct.</td></tr><tr><td>1001</td><td>The merchant does not exist</td><td>The merchant does not exist</td></tr><tr><td>1009</td><td>This order has exceeded the valid refund time</td><td>Unable to refund since exceeding the refund available period</td></tr><tr><td>1010</td><td>The refund amount does not match the transaction amount</td><td>Refund amount is not correct</td></tr><tr><td>1023</td><td>Insufficient account balance</td><td>Balance is not enough.</td></tr><tr><td>1024</td><td>Invalid order amount or incorrect format</td><td>Invalid amount</td></tr><tr><td>1026</td><td>Invalid transaction expiration time</td><td>Invalid transaction expire time</td></tr><tr><td>1029</td><td>The country code does not match the currency</td><td>The country code is not matched with the currency code.</td></tr><tr><td>1030</td><td>The payment method does not support refunds</td><td>This payment method is unable to raise refund.</td></tr><tr><td>1031</td><td>Channel service providers accept failure</td><td>Fail to process by the payment provider.</td></tr><tr><td>1032</td><td>The refund currency does not match the original order transaction currency</td><td>Refund currency doesn't match with the original order currency.</td></tr><tr><td>1036</td><td>The current payment method is not available</td><td>This payment method is not available.</td></tr><tr><td>1037</td><td>Invalid or incorrect account format</td><td>Invalid Account Number</td></tr><tr><td>1038</td><td>This order amount is not acceptable</td><td>No payment method supports this amount.</td></tr><tr><td>1039</td><td>The order has been paid, please do not repeat the request</td><td>This order has been paid. </td></tr><tr><td>1040</td><td>The requested version number is not supported</td><td>Invalid version number</td></tr><tr><td>1041</td><td>Payment method requested is not supported</td><td>Invalid payment method</td></tr><tr><td>1042</td><td>The payment method does not meet the quota</td><td>This payment method does not support the amount.</td></tr><tr><td>1044</td><td>The order has been closed over time</td><td>This order is closed due to timeout.</td></tr><tr><td>4000</td><td>Request parameter format error</td><td>Check parameters, format is not correct.</td></tr><tr><td>9994</td><td>Request frequency is too high, please try again later</td><td>Request too frequently. Slow down and try later.</td></tr><tr><td>9998</td><td>Parameter is null</td><td>Wrong parameter, something is empty.</td></tr><tr><td>9999</td><td>Business execution failure identification</td><td>System is busy.</td></tr><tr><td>P01</td><td>Corresponding to the order in payment</td><td>Payment under process.</td></tr><tr><td>F100</td><td>User cancelled</td><td>Transaction cancelled by user</td></tr><tr><td>F150</td><td>The user timed out and did not complete the payment</td><td>Transaction expired.</td></tr><tr><td>F300</td><td>The bank side failed to accept the payment</td><td>Transaction failed at the bank's side.</td></tr><tr><td>F301</td><td>Wrong bank card CVV</td><td>Invalid CVV.</td></tr><tr><td>F302</td><td>The payment information provided by the user has not been verified</td><td>Transaction failed at bank end due to authentication failed.</td></tr><tr><td>F304</td><td>Wrong card CVV or expiry date</td><td>CVV or expiry date is incorrect.</td></tr><tr><td>F305</td><td>Bank rejection</td><td>Payment has been declined by bank.</td></tr><tr><td>F310</td><td>Password or dynamic password failed authentication</td><td>Wrong Password or OTP.</td></tr><tr><td>F322</td><td>UPI PIN is not set</td><td>UPI PIN is not set.</td></tr><tr><td>F325</td><td>The number of PIN attempts exceeded the limit</td><td>Exceeded PIN retry limit.</td></tr><tr><td>F350</td><td>Insufficient account balance</td><td>Insufficient account balance. </td></tr><tr><td>F360</td><td>The amount exceeds the user's payment limit</td><td>Amount exceeds balance limit.</td></tr><tr><td>F363</td><td>The amount exceeds the daily limit</td><td>Transaction failed at bank end due to user exceed daily amount limit.</td></tr><tr><td>F364</td><td>The amount exceeds the monthly limit</td><td>Transaction failed at bank end due to user exceed monthly amount limit.</td></tr><tr><td>F365</td><td>The amount exceeds daily transaction times</td><td>Transaction failed at bank end due to user exceed daily number of transactions limit.</td></tr><tr><td>F366</td><td>The amount exceeds monthly transaction times</td><td>Transaction failed at bank end due to user exceed monthly number of transactions limit.</td></tr><tr><td>F400</td><td>Refused for bank risk control reasons</td><td>Transaction is delined due to risk control</td></tr><tr><td>F401</td><td>Bank rejection</td><td>Bank refused to process.</td></tr><tr><td>F410</td><td>Payment failure due to timeout in the banking system or subsequent systems</td><td>Order closed due to time out.</td></tr><tr><td>F500</td><td>The payment information provided by the user is incorrect</td><td>Certain payment detail is not correct.</td></tr><tr><td>F501</td><td>Invalid or incorrect bank card number</td><td>Invalid or wrong card number</td></tr><tr><td>F502</td><td>Unsupported bank card organization</td><td>Unable to process due to the card orgnization is not supported.</td></tr><tr><td>F503</td><td>The expiration date of the card has not been verified</td><td>Card expiry date is not correct.</td></tr><tr><td>F504</td><td>The card name has not been verified</td><td>Card holder name is not correct.</td></tr><tr><td>F505</td><td>Unsupported international card</td><td>International card is not supported.</td></tr><tr><td>F506</td><td>Card or account frozen unavailable</td><td>Unable to process due to card/account suspended. </td></tr><tr><td>F507</td><td>Invalid bank card</td><td>Invalid or wrong card number</td></tr><tr><td>F508</td><td>Dynamic captcha request overlimit</td><td>Exceeded OTP request limit.</td></tr><tr><td>F512</td><td>Dynamic verification code error or invalid</td><td>Invalid OTP or expired OTP entered.</td></tr><tr><td>F514</td><td>Payment account not registered</td><td>Payment account is not registered.</td></tr><tr><td>F515</td><td>Incorrect or invalid payment account</td><td>Invalid account number</td></tr><tr><td>F516</td><td>OTP verification times exceed the limit</td><td>Exceeded OTP validate limit.</td></tr><tr><td>F520</td><td>The phone number is not correct</td><td>Mobile number is not correct.</td></tr><tr><td>F521</td><td>Unsupported carriers</td><td>Numbers from this operator are currently not supported. </td></tr><tr><td>F523</td><td>Account frozen or restricted</td><td>Account blocked or frozen.</td></tr><tr><td>F524</td><td>Incorrect or invalid UPI account</td><td>Invalid UPI ID.</td></tr><tr><td>F525</td><td>The phone number associated with the UPI account has been changed</td><td>Registered Mobile number linked to the account has been changed/removed.</td></tr><tr><td>F600</td><td>Channel service providers accept failure</td><td>Fail to process by the payment provider.</td></tr><tr><td>F700</td><td>Channel service provider system abnormal</td><td>Technical error occurred.</td></tr><tr><td>F810</td><td>The payment channel is temporarily unavailable</td><td>This payment method is not available currently.</td></tr><tr><td>F830</td><td>Due to network problems, channel service providers accept failure</td><td>Provider failed to process due to network issue.</td></tr></table>


## 4.  Bank Code

### 4.1 Indonesia

<table><thead><tr><td>Bank Code</td><td>Bank</td></tr></thead><tr><td>ACEH</td><td>BPD Aceh</td></tr><tr><td>ACEH_UUS</td><td>BPD Aceh UUS</td></tr><tr><td>AGRIS</td><td>Bank Agris</td></tr><tr><td>AGRONIAGA</td><td>Bank BRI Agroniaga</td></tr><tr><td>AMAR</td><td>Bank Amar Indonesia (formerly Anglomas International Bank)</td></tr><tr><td>ANZ</td><td>Bank ANZ Indonesia</td></tr><tr><td>ARTA_NIAGA_KENCANA<!--=td--></td><td>Bank Arta Niaga Kencana</td></tr><tr><td>ARTHA</td><td>Bank Artha Graha International</td></tr><tr><td>ARTOS</td><td>Bank Artos Indonesia</td></tr><tr><td>BALI</td><td>BPD Bali</td></tr><tr><td>BAML</td><td>Bank of America Merill-Lynch</td></tr><tr><td>BANGKOK</td><td>Bangkok Bank</td></tr><tr><td>BANTEN</td><td>BPD Banten (formerly Bank Pundi Indonesia)</td></tr><tr><td>BCA</td><td>Bank Central Asia (BCA)</td></tr><tr><td>BCA_SYR</td><td>Bank Central Asia (BCA) Syariah</td></tr><tr><td>BENGKULU</td><td>BPD Bengkulu</td></tr><tr><td>BISNIS_INTERNASIONAL</td><td>Bank Bisnis Internasional</td></tr><tr><td>BJB</td><td>Bank BJB</td></tr><tr><td>BJB_SYR</td><td>Bank BJB Syariah</td></tr><tr><td>BNI</td><td>Bank Negara Indonesia (BNI)</td></tr><tr><td>BNI_SYR</td><td>Bank BNI Syariah</td></tr><tr><td>BNP_PARIBAS</td><td>Bank BNP Paribas</td></tr><tr><td>BOC</td><td>Bank of China (BOC)</td></tr><tr><td>BRI</td><td>Bank Rakyat Indonesia (BRI)</td></tr><tr><td>BRI_SYR</td><td>Bank Syariah BRI</td></tr><tr><td>BTN</td><td>Bank Tabungan Negara (BTN)</td></tr><tr><td>BTN_UUS</td><td>Bank Tabungan Negara (BTN) UUS</td></tr><tr><td>BTPN_SYARIAH</td><td>BTPN Syariah (formerly Bank Sahabat Purba Danarta and Bank Tabungan Pensiunan Nasional UUS)</td></tr><tr><td>BUKOPIN</td><td>Bank Bukopin</td></tr><tr><td>BUKOPIN_SYR</td><td>Bank Syariah Bukopin</td></tr><tr><td>BUMI_ARTA</td><td>Bank Bumi Arta</td></tr><tr><td>CAPITAL</td><td>Bank Capital Indonesia</td></tr><tr><td>CCB</td><td>China Construction Bank Indonesia (formerly Bank Antar Daerah and Bank Windu Kentjana International)</td></tr><tr><td>CENTRATAMA</td><td>Centratama Nasional Bank</td></tr><tr><td>CHINATRUST</td><td>Bank Chinatrust Indonesia</td></tr><tr><td>CIMB</td><td>Bank CIMB Niaga</td></tr><tr><td>CIMB_UUS</td><td>Bank CIMB Niaga UUS</td></tr><tr><td>CITIBANK</td><td>Citibank</td></tr><tr><td>COMMONWEALTH</td><td>Bank Commonwealth</td></tr><tr><td>DAERAH_ISTIMEWA</td><td>BPD Daerah Istimewa Yogyakarta (DIY)</td></tr><tr><td>DAERAH_ISTIMEWA_UUS</td><td>BPD Daerah Istimewa Yogyakarta (DIY) UUS</td></tr><tr><td>DANAMON</td><td>Bank Danamon</td></tr><tr><td>DANAMON_UUS</td><td>Bank Danamon UUS</td></tr><tr><td>DBS</td><td>Bank DBS Indonesia</td></tr><tr><td>DEUTSCHE</td><td>Deutsche Bank</td></tr><tr><td>DINAR_INDONESIA</td><td>Bank Dinar Indonesia</td></tr><tr><td>DKI</td><td>Bank DKI</td></tr><tr><td>DKI_UUS</td><td>Bank DKI UUS</td></tr><tr><td>EXIMBANK</td><td>Indonesia Eximbank (formerly Bank Ekspor Indonesia)</td></tr><tr><td>FAMA</td><td>Bank Fama International</td></tr><tr><td>GANESHA</td><td>Bank Ganesha</td></tr><tr></tr><tr><td>HANA</td><td>Bank Hana</td></tr><tr><td>HARDA_INTERNASIONAL</td><td>Bank Harda Internasional</td></tr><tr><td>HSBC</td><td>Hongkong and Shanghai Bank Corporation (HSBC) (formerly Bank Ekonomi Raharja)</td></tr><tr><td>ICBC</td><td>Bank ICBC Indonesia</td></tr><tr><td>INA_PERDANA</td><td>Bank Ina Perdania</td></tr><tr><td>INDEX_SELINDO</td><td>Bank Index Selindo</td></tr><tr><td>INDIA</td><td>Bank of India Indonesia</td></tr><tr><td>JAMBI</td><td>BPD Jambi</td></tr><tr><td>JAMBI_UUS</td><td>BPD Jambi UUS</td></tr><tr><td>JASA_JAKARTA</td><td>Bank Jasa Jakarta</td></tr><tr><td>JAWA_TENGAH</td><td>BPD Jawa Tengah</td></tr><tr><td>JAWA_TENGAH_UUS</td><td>BPD Jawa Tengah UUS</td></tr><tr><td>JAWA_TIMUR</td><td>BPD Jawa Timur</td></tr><tr><td>JAWA_TIMUR_UUS</td><td>BPD Jawa Timur UUS</td></tr><tr><td>JPMORGAN</td><td>JP Morgan Chase Bank</td></tr><tr><td>JTRUST</td><td>Bank JTrust Indonesia (formerly Bank Mutiara)</td></tr><tr><td>KALIMANTAN_BARAT</td><td>BPD Kalimantan Barat</td></tr><tr><td>KALIMANTAN_BARAT_UUS</td><td>BPD Kalimantan Barat UUS</td></tr><tr><td>KALIMANTAN_SELATAN<!--=td--></td><td>BPD Kalimantan Selatan</td></tr><tr><td>KALIMANTAN_SELATAN_UUS</td><td>BPD Kalimantan Selatan UUS</td></tr><tr><td>KALIMANTAN_TENGAH</td><td>BPD Kalimantan Tengah</td></tr><tr><td>KALIMANTAN_TIMUR</td><td>BPD Kalimantan Timur</td></tr><tr><td>KALIMANTAN_TIMUR_UUS</td><td>BPD Kalimantan Timur UUS</td></tr><tr><td>KESEJAHTERAAN_EKONOMI</td><td>Bank Kesejahteraan Ekonomi</td></tr><tr><td>LAMPUNG</td><td>BPD Lampung</td></tr><tr><td>MALUKU</td><td>BPD Maluku</td></tr><tr><td>MANDIRI</td><td>Bank Mandiri</td></tr><tr><td>MANDIRI_SYR</td><td>Bank Syariah Mandiri</td></tr><tr><td>MANDIRI_TASPEN</td><td>Mandiri Taspen Pos (formerly Bank Sinar Harapan Bali)</td></tr><tr><td>MASPION</td><td>Bank Maspion Indonesia</td></tr><tr><td>MAYAPADA</td><td>Bank Mayapada International</td></tr><tr><td>MAYBANK</td><td>Bank Maybank (formerly BII)</td></tr><tr><td>MAYBANK_SYR</td><td>Bank Maybank Syariah Indonesia</td></tr><tr><td>MAYORA</td><td>Bank Mayora</td></tr><tr><td>MEGA</td><td>Bank Mega</td></tr><tr><td>MEGA_SYR</td><td>Bank Syariah Mega</td></tr><tr><td>MESTIKA_DHARMA</td><td>Bank Mestika Dharma</td></tr><tr><td>MITRA_NIAGA</td><td>Bank Mitra Niaga</td></tr><tr><td>MITSUI</td><td>Bank Sumitomo Mitsui Indonesia</td></tr><tr><td>MIZUHO</td><td>Bank Mizuho Indonesia</td></tr><tr><td>MNC_INTERNASIONAL</td><td>Bank MNC Internasional</td></tr><tr><td>MUAMALAT</td><td>Bank Muamalat Indonesia</td></tr><tr><td>MULTI_ARTA_SENTOSA<!--=td--></td><td>Bank Multi Arta Sentosa</td></tr><tr><td>NATIONALNOBU</td><td>Bank Nationalnobu</td></tr><tr><td>NUSA_TENGGARA_BARAT</td><td>BPD Nusa Tenggara Barat</td></tr><tr><td>NUSA_TENGGARA_BARAT_UUS</td><td>BPD Nusa Tenggara Barat UUS</td></tr><tr><td>NUSA_TENGGARA_TIMUR</td><td>BPD Nusa Tenggara Timur</td></tr><tr><td>NUSANTARA_PARAHYANGAN</td><td>Bank Nusantara Parahyangan</td></tr><tr><td>OCBC</td><td>Bank OCBC NISP</td></tr><tr><td>OCBC_UUS</td><td>Bank OCBC NISP UUS</td></tr><tr><td>OKE</td><td>Bank Oke Indonesia (formerly Bank Andara)</td></tr><tr><td>PANIN</td><td>Bank Panin</td></tr><tr><td>PANIN_SYR</td><td>Bank Panin Syariah</td></tr><tr><td>PAPUA</td><td>BPD Papua</td></tr><tr><td>PERMATA</td><td>Bank Permata</td></tr><tr><td>PERMATA_UUS</td><td>Bank Permata UUS</td></tr><tr><td>PRIMA_MASTER</td><td>Prima Master Bank</td></tr><tr><td>QNB_INDONESIA</td><td>Bank QNB Indonesia (formerly Bank QNB Kesawan)</td></tr><tr><td>RABOBANK</td><td>Bank Rabobank International Indonesia</td></tr><tr><td>RBS</td><td>Royal Bank of Scotland (RBS)</td></tr><tr><td>RESONA</td><td>Bank Resona Perdania</td></tr><tr><td>RIAU_DAN_KEPRI</td><td>BPD Riau Dan Kepri</td></tr><tr><td>RIAU_DAN_KEPRI_UUS<!--=td--></td><td>BPD Riau Dan Kepri UUS</td></tr><tr><td>ROYAL</td><td>Bank Royal Indonesia</td></tr><tr><td>SAHABAT_SAMPOERNA</td><td>Bank Sahabat Sampoerna</td></tr><tr><td>SBI_INDONESIA</td><td>Bank SBI Indonesia</td></tr><tr><td>SHINHAN</td><td>Bank Shinhan Indonesia (formerly Bank Metro Express)</td></tr><tr><td>SINARMAS</td><td>Sinarmas</td></tr><tr><td>SINARMAS_UUS</td><td>Bank Sinarmas UUS</td></tr><tr><td>STANDARD_CHARTERED<!--=td--></td><td>Standard Charted Bank</td></tr><tr><td>SULAWESI</td><td>BPD Sulawesi Tengah</td></tr><tr><td>SULAWESI_TENGGARA</td><td>BPD Sulawesi Tenggara</td></tr><tr><td>SULSELBAR</td><td>BPD Sulselbar</td></tr><tr><td>SULSELBAR_UUS</td><td>BPD Sulselbar UUS</td></tr><tr><td>SULUT</td><td>BPD Sulut</td></tr><tr><td>SUMATERA_BARAT</td><td>BPD Sumatera Barat</td></tr><tr><td>SUMATERA_BARAT_UUS<!--=td--></td><td>BPD Sumatera Barat UUS</td></tr><tr><td>SUMSEL_DAN_BABEL</td><td>BPD Sumsel Dan Babel</td></tr><tr><td>SUMSEL_DAN_BABEL_UUS</td><td>BPD Sumsel Dan Babel UUS</td></tr><tr><td>SUMUT</td><td>BPD Sumut</td></tr><tr><td>SUMUT_UUS</td><td>BPD Sumut UUS</td></tr><tr><td>TABUNGAN_PENSIUNAN_NASIONAL</td><td>Bank Tabungan Pensiunan Nasional</td></tr><tr><td>TOKYO</td><td>Bank of Tokyo Mitsubishi UFJ</td></tr></table>

# FAQ

## 1. Technical Question

### 1.1 Payment Service


#### 1.1.1 "ERR_UNKNOWN_URL_SCHEME" error occurred when using GoPay

<h3>Question：</h3>

In case customer choose Gopay, the page show loading failed and presenting "ERR_UNKNOWN_URL_SCHEME" error.
<h3>Answer：</h3>

If the container to open API standard checkout is Android's WebView, you need to override WebViewClient. Here is the sample code.
```
public class TestWebViewClient extends WebViewClient {
    private Context mContext;

    public TestWebViewClient(Context context) {
        mContext = context;
    }

    @Override
    public boolean shouldOverrideUrlLoading(WebView view, String url) {
        if(shouldOverrideUrlLoading(url))
            return true;
        return super.shouldOverrideUrlLoading(view, url);
    }

    @TargetApi(Build.VERSION_CODES.LOLLIPOP)
    @Override
    public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
        String url = request.getUrl().toString();
        if(shouldOverrideUrlLoading(url))
            return true;
        return super.shouldOverrideUrlLoading(view, request);
    }

    private boolean shouldOverrideUrlLoading(String url) {
        if (!TextUtils.isEmpty(url) && url.startsWith("gojek://")) {
            Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(url));
            mContext.startActivity(intent);
            return true;
        }
        return false;
    }
}
```
**Click to download：**[GoPayExample](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-02-18/5e4b595082c99.zip "[GoPayExample.zip")

#### 1.1.2 "The network connection is unstable. Please try again later." error occurred when using DANA

<h3>Question：</h3>

In case customer choose DANA, the page shows loading failed and presenting "The network connection is unstable.Please try again later" error.

<h3>Answer：</h3>

If the container to open PaySDK checkout is Android's WebView, you need to set the WebView's WebSettings property. The code is as follows.
```
webSettings.setDomStorageEnabled(true);
webSettings.setTextZoom(100);
webSettings.setUseWideViewPort(true);
```

### 1.2 Config Settings

#### 1.2.1 How to get Secret Key?

You can enter “Config” – “Settings” page to get and modify the secret key.
When configuring, please pay attention to the environment (testing environment or production environment).

#### 1.2.2 How to configure callback URL?

There are two ways to configure callback URL:
1. Admin account (or other operators with “Config” function) can enter “Config” – “Settings” page of Merchant Platform to config and modify callback URL.
2. You can configure the callback URL in requested parameters. [More Details](#config_description_link "More Details")
Notice: The callback URL configured by the interface has higher priority than the URL which configured by the Merchant Platform.

#### 1.2.3 Why can't I generate a secret key?
Please confirm the status of your contract whether it is valid first.
If failed to generate the secret key, please contact SHAREit Pay for asisstance.

#### 1.2.4 Why didn't I get a callback notification？

1. Please confirm you have set the callback address.
2. Please confirm the callback address you set is correct.
3. If it is still failed, please contact SHAREit Pay for asisstance.

## 2. Merchant Platform

### 2.1 Account Management

#### 2.1.1 How to get your account?

The login account is created by SHAREit. You will receive an activation email from SHAREit, please make sure that you have activated your account before starting to use.

#### 2.1.2 Why does it show "Not exist" or "Not activate" when login the account?

The new account needs to be activated by email and you need to change your password to login your account at the first time.

#### 2.1.3 What should you do if the activation link is invalid?

If you failed to open the activation link and activate your account in 24 hours, the link will be invalid to make sure the security of your account.
You can just resend the activation email by your admin account.

#### 2.1.4 What should you do if forget your password?

There is a “Forget Password” button in the lower right corner of the login page.
You can reset the password by clicking it.

#### 2.1.5 How to change the login password?

You can click your avatar and select the "Change Password" button to enter the password modification page in Merchant Platform.

#### 2.1.6 How to switch the MIDs in your account?

If your account bound multiple MIDs, you can check the different MIDs by clicking the merchant name on the top right corner. You can find the current MID information by the high light area.

### 2.2 Language & Timezone

#### 2.2.1 How to switch the language?

We support Chinese and English versions for now. You can switch them by 2 ways:
1. You can find the switch button below the landing page.
2. You can switch the languages by clicking your avatar after login your account.

#### 2.2.2 How to check and switch the time zone?

There are 3 time zone setting types:
> Control the time zone of the whole platform

The default time zone is the same with your browser’s. You can set it by clicking your avatar and setting the “Timezone Setting”.

> Control the time zone of the transaction searching
>
Switch the time zone on the “Order Search” page to deal with the transaction checking. This time only applies to the “Transaction Date”. If the time zone is set by both “a” and “b”, it will be displayed in “b” time zone. If the page is reloaded, the time zone will revert to the default one.
![](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-02/5e5ca4b31a69e.png)
> Control the time zone of the download reports

When downloading order reports, users can set the time zone separately. If the time zone is set by both “a”, “b” and “c”, it will be displayed in “c” time zone.

#### 2.2.3 Why the time is different with other people’s page?

Please make sure that you have set the same time zone.

#### 2.2.4 Why the transaction time from the same report is different?

Please make sure you have set the same time zone before you download the report.

### 2.3 Refund Service

> Restricted by the channel, only orders paid from Indian support to initiate refunds. If the refund request is successfully accepted, the funds will be returned to the customer’s bank card or account within 1-21 days

#### 2.3.1 How to initiate a refund？

You can initiate a refund by two ways:

##### a. Merchant Platform

1. Enter “Order Search” – “Payment” page.
2. Search the Order ID which you wanna refund to enter “Order Detail” page.
3. Click “Initiate a refund”.
![](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-09/5e65e2fb5dda6.png)

##### b. API

You can initiate a refund request via a API. [More Details](#refund_request_link "More Details")


#### 2.3.2 Why can’t I initiate a refund?

An order needs to meet the following conditions to initiate a refund:
1. Only successfully paid orders can be refunded.
2. Orders already in the refund process cannot be refunded again.
3. Orders that have been successfully refunded cannot be refunded again.
4. Refund can be initiated within 180 days of successful order payment.
5. Please ensure that the account balance is sufficient for the refund.
6. Currently, only Indian payment methods support refunds. Payment methods in other countries are not supported now.
7. Please confirm whether the operator has permission to request a refund.

If the order does not meet the conditions but still need to be refunded, it is recommended to use SHAREit Pay's disbursement service to refund. For more information, please contact service@shareitpay.com.


#### 2.3.3 When will the user get his/her refund?

If the refund request is successfully accepted, the funds will be returned to the customer’s bank card or account within 1-21 days. In case of Net banking transactions, certain government banks may take some more days.

#### 2.3.4 In which account will the user receive the refund amount?

The refund amount will be returned to the user account in the original transaction method.
For example: The user paid through Paytm Wallet. If refund successfully, the amount will be returned to the user's Paytm Wallet account.


#### 2.3.5 How to pay the refund amount？

SHAREit Pay will deduct the refund amount from your unavailable balance first. If there is insufficient amount in the unavailable balance, the refund amount will be deducted from the available balance.

#### 2.3.6 What to do if the refund balance is insufficient？

If your balance is insufficient, you can enter the “Top up” – “Account” page and follow the steps to complete the top-up.

#### 2.3.7 Why the refund status shows success, but the customer does not receive the money?

The success status only indicates that the channel has successfully accepted the refund application. Refund will be initiated on the same day (provided you have enough funds in your account). It will take between 1 and 21 days for the refund amount to reflect in your customer’s bank account. In case of Net banking transactions, certain government banks may take some more days.
Restricted by the channel, the refund status is only for querying whether the application is successful, and it does not support querying the actual status of refund processing. However, various channels generally follow the following rules: If the refund request is successfully accepted, the funds will be returned to the customer’s bank card or account within 1-21 days.
If there is a customer complaint, you can answer the customer according to the above explanation.
Any other questions, you can contact SHAREit Pay for after-sales support.


#### 2.3.8 Can I initiate a refund for an order that has been rejected or refund failed?

Of course, you can. Regardless of the order being rejected or refunded failure, as long as it is within the validity period of the refund, you can initiate a refund application again.

#### 2.3.9 Can I initiate a refund for a settled order?

Of course, you can. As long as the order is eligible to initiate a refund, the refund will not be affected even if settled.

#### 2.3.10 How to get refund approval function?

Please contact SHAREit Pay to add the approval function.
If it’s already enabled, please contact the admin account (or other operators with “Users” function) to change your permission.

### 2.4 Settlement Service

#### 2.4.1 Why has the settlement cycle arrived but I have not received a settlement transfer?

Orders that meet the settlement conditions will be transferred within 1 working day of China. If you not received it, the possible reasons are as follows:
1. Please confirm whether the minimum settlement limit is agreed in the contract, if the settlement amount that has not reached the specified amount will not be transferred.
2. If the bank suspends services during local holidays, the transfer time will be postponed.
After the transfer is successful, SHAREit Pay will send you a notification email.

#### 2.4.2 How do I change my settlement bank account information?

Settlement bank card information needs to be provided at the time of contract signing. If you want to change it, please contact SHAREit Pay and provide relevant certificates.

#### 2.4.3 How to download settlement information in batches?

1. Enter the “Settlement” page.
2. Click “Download” button after completing the filter items.
Please notice that you can set the time zone as you need on this page and the time of the transactions will be updated accordingly.

#### 2.4.4 What is the difference between transaction amount, settlement amount and transfer amount?

> Transaction Amount

The transaction amount is the amount and currency actually paid by the user.
> Settlement Amount

Settlement Amount = Transaction Amount - (Total Tax + Total Commission + Refund Amount)
The currencies involved here are the currencies actually paid by users
> Transfer Amount

The transfer amount is the actual transfer amount.
If there is cross-border settlement, the currency here should be the converted currency.
> Please notice that the refund amount may include orders settled previously.

#### 2.4.5 What is transaction volume?

Transaction volume is the number of original transactions contained in the settlement cycle.

#### 2.4.6 What is service charge?

The service charge is the transfer handling fee charged by the bank, which will be deducted from your settlement amount.

#### 2.4.7 If there is cross-currency settlement, what is the conversion rate?

If cross-currency settlement exists, it will be converted at the exchange rate on the day of the transfer bank.

#### 2.4.8 How to view the details of a settlement?

You can view the details as follows:
1. Enter “Settlement” page.
2. Search Bank Order ID or Settlement ID to enter “Settlement Detail” page.
3. Click “Download” button to download Settlement information.

#### 2.4.9 How to receive settlement notification email?

When the settlement amount is successfully transferred, the admin of Merchant Platform and “Finance” contact will receive an email notification.
![](http://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-09/5e65d9516edac.png)
>If you want more than one person to receive the settlement notification email, it is recommended to fill in the group email address in the "financial" contact email.

#### 2.4.10 Why does the volume of settled orders in the settlement details not match the volume of successful orders on the “Dashboard” page?

The volume of successful orders shown in the “Dashboard” has been displayed according to the orders’ created date.
The volume of orders in the settlement details has been settled according to the orders’ completed time.
They have two different statistical dimensions, so the results are different.
It is recommended that you can enter “Order Search” - “Payment” page to download Order Details to reconcile.

### 2.5 Balance Management

#### 2.5.1 How to check my balance?

There are two ways to check your account balance:
1. Enter “Balance” – “Account” page to check your account balance.
2. Enter “Balance Alerts” – “Balance” – “Account” page to configure balance alert rules. When your account balance is less than or equal to the alert value, SHAREit Pay will send you an email to notify you.

#### 2.5.2 What is available balance? What is unavailable balance?

"Available balance" is your top-up amount, which can be used for disbursement and refund.
"Unavailable balance" is the amount which is going to be settled. It is not available for disbursement, but can be used for refund.

#### 2.5.3 How to check the balance movements history?

You can enter “Balance” – “Account” page to check the available balance movements history.

#### 2.5.4 How to top up?

You can enter “Balance” – “Account” page and follow the steps to complete the top-up.

#### 2.5.5 How to top up across currencies?

If you want to top up across currencies, please select your transfer currency and amount when submitting the top-up application.
We will recharge your account according to the actual amount we received after converting. The exchange fee is based on the exchange rate of the transfer bank.

### 2.6 Merchant Info

#### 2.6.1 What is a Merchant ID (MID) and where can I find it?

Merchant ID is the unique identification number for your merchant Account. For any issue that you would face, we will quickly solve it by your unique MID.
There are two ways to get your MID:
1. Click the merchant name at the upper right to get it.
2. Enter "Profile" - "Setting" page to get it.

#### 2.6.2 How to view and edit basic information about the merchant?

Enter "Profile" - "Setting" page to check the general and settlement info of the merchant. You can modify your “Contact Address”, and other information could be changed by SHAREit Pay only.

#### 2.6.3 How to change the display name of the merchant?

The display name will be displayed on the merchant platform and check-out page.
Due to channel restrictions, please contact the SHAREit Pay to make modification and provide the reason and proof.

#### 2.6.4 Why can't I delete Business Contact Information?

Business contact information is mandatory and cannot be deleted. It can only be edited.

#### 2.6.5 How to check the available service information of the merchants?

Enter "Profile" - "Setting" page and click "Show Detail" to view information about available services.

#### 2.6.6 How to change the payment product?
> Production environment

The payment products in the production environment are determined by the signed contract. If you want to change it, please contact your account manager and sign a new contract.
> Testing environment

Please contact your account manager to change it.

### 2.7 Payment Service

#### 2.7.1 How to check the status of orders?

There are 3 ways to check the status of orders:
1. You can enter “Order Search” - “Payment” page to search the status.
2. You can check the order status by receiving “Notification Callback”. [More Details](#notify_callback_link "More Details")
3. You can get the transaction status by using “Result Query”. [More Details](#android_sdk_payment_link "More Details")

#### 2.7.2 How to check orders from different time zone?

You can switch the time zone on the “Order Search” page to deal with the transaction checking. This time only applies to the “Transaction Date”. If the page is reloaded, the time zone will revert to the default one.
![](https://docs-server.shareitpay.in/server/../Public/Uploads/2020-03-02/5e5ca4bcded2f.png)

#### 2.7.3 How to download orders?

You can download the transaction reports as follows:
1. Enter “Order Search” - “Payment” page.
2. Click “Download” button after completing the filter items.
Please notice that you can set the time zone as you need on this page and the time of the transactions will be updated accordingly.

#### 2.7.4 Why the time of the same transaction on search page and detail page is different?

Please make sure that if you have set a same time zone on these two pages.
The time on “Order Search” page is controlled by “Timezone”. This time only applies to the “Transaction Date”.
The time on “Order Detail” page is only controlled by the whole time zone which can be set by clicking your avatar.

#### 2.7.5.What to do if the inquiry order does not exist?

First of all, you should make sure that the Order ID is correct. If you still can’t find it, maybe this order is only created in your system, but not yet by our side, mainly caused by two conditions as follows:
1. Exiting the page too quickly when the user enter the check-out page.
2. Exiting the check-out page before the page has been fully loaded.

## 3. Customer Complaints

### 3.1 What to do if the transaction order does not exist?

First of all, you should make sure that the Order ID is correct. If you still unable to find it, maybe this order is only created in your system, but not yet synchronized with our system, which is mainly caused by two conditions as follows:
1.  The customer enters the checkout page but exits too quickly.
2.  The customer exits the checkout page before the page has been fully loaded.

### 3.2 Why the refund status shows success, but the customer does not receive the money?

The success status only indicates that the channel has successfully accepted the refund application. Refund will be initiated on the same day (provided you have enough funds in your account). It will take between 1 and 21 days for the refund amount to reflect in your customer’s bank account. In case of Net banking transactions, certain government banks may take some more days.
Restricted by the channel, the refund status is only for querying whether the application is submitted successful, and it does not support querying the actual status of refund processing. However, various channels generally follow the following rules: If the refund request is successfully accepted, the funds will be returned to the customer’s bank card or account within 1-21 days.
If there is a customer complaint, you can reply the customer according to the above explanation.
Any other questions, please contact SHAREit Pay for after-sales support.


### 3.3 Why does the customer report that the amount has been successfully deducted, but the order status is still failure?

The possible reason is that the customer did not complete the payment in time, which means the customer did not complete the payment successfully until the order has timed out and closed.
In such cases, you can directly handle the order as failure status. We will refund this amount to customer’s account. It will take between 1 and 21 days for the refund amount to reflect in your customer’s bank account. In case of Net banking transactions, certain government banks may take some more days.

### 3.4 Why can't I enter OTP when using Paytm?

Paytm restricts OTP request's times due to Anti-brush mechanism and cost considerations.
Paytm does not specify the frequency of OTP, but according to our test results are about 10 times in 10 minutes.
If the user needs to lift OTP restrictions, please contact Paytm.