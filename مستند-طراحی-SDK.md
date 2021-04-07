**<h1 dir="rtl">مستند طراحی SDK آتین</h1>**

<p dir="rtl">سند پیش‌رو به منظور طراحی و پیاده SDK احراز هویت آتین طراحی شده است. هدف از پیاده‌سازی SDK رسیدن به دقت، امنیت و سهولت توسعه در زبان‌های مقصد می‌باشد. در توضیح تمامی مراحل در رابطه با جزئیات  و الگوریتم‌های به کار گرفته شده، به مستند <a href="https://github.com/authiniam/authin-doc">راهنمای اتصال از طریق پروتکل‌های OAuth 2.0 و OpenID Connect</a> اشاره شده است، لذا مطالعه مستند مذکور ضروری می‌باشد.</p>

<p dir="rtl">به صورت کلی SDK باید شامل ۷ بخش زیر باشد:</p>
<ol dir="rtl">
	<li><a href="#authorization_url">تولید Authorization Url</a></li>
    <li><a href="#get_token">دریافت توکن</a></li>
    <li><a href="#get_pub_key">دریافت لیست گواهی‌های دیجیتال</a></li>
    <li><a href="#validate_token">اصالت‌سنجی و تجزیه توکن</a></li>
    <li><a href="#refresh_token">به روز رسانی توکن (Refresh Token)</a></li>
    <li><a href="#logout">خروج و تولید Logout Url</a></li>
    <li><a href="#user_info">دریافت اطلاعات کاربر</a></li>
</ol>

<br/>

**<h2 id="authorization_url" dir="rtl">1. تولید <code>Authorization Url</code></h2>**
<p dir="rtl">ساخت <code>Authorization Url</code> با توجه به توضیحات <a href="https://github.com/authiniam/authin-doc#%D9%85%D8%B1%D8%AD%D9%84%D9%87-%D8%A7%D9%88%D9%84">Authorization Code Flow (مرحله اول)</a>  طبق مشخصات زیر:</p>

<table>
    <thead>
        <tr>
            <th>نام پارامتر ورودی</th>
            <th>نوع داده</th>
            <th>نمونه ورودی</th>
            <th>نمونه پارامتر در خروجی<sup>1</sup></th>
            <th>اجباری</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>baseUrl</td>
            <td>String</td>
            <td>"https://demo.authin.ir"</td>
            <td>"https://demo.authin.ir/openidauthorize"<sup>2</sup></td>
            <td style="text-align: center;">✔️</td>
        </tr>
         <tr>
            <td>clientId</td>
            <td>String</td>
            <td>"49176ac0-a969-4158-ad40-9db0180e2fcb"</td>
            <td>بدون تغییر</td>
            <td style="text-align: center;">✔️</td>
        </tr>
        <tr>
            <td>redirectUri</td>
            <td>String</td>
            <td>"https://example.com/callback"</td>
            <td>بدون تغییر</td>
            <td style="text-align: center;">✔️</td>
        </tr>
        <tr>
            <td>responseType<sup>3</sup></td>
            <td>String</td>
            <td>"code"</td>
            <td>بدون تغییر</td>
            <td style="text-align: center;">✔️</td>
        </tr>
        <tr>
            <td>scope<sup>4</sup></td>
            <td>Colection of string</td>
            <td>["openid", "profile"]</td>
            <td>"openid profile"</td>
            <td style="text-align: center;">✔️</td>
        </tr>
        <tr>
            <td>state</td>
            <td>String</td>
            <td>"xyzABC123"</td>
            <td>بدون تغییر</td>
            <td></td>
        </tr>
        <tr>
            <td>idTokenInfoClaim</td>
            <td>Colection of string</td>
            <td>["national_code", "email"]</td>
            <td rowspan="2">{"userinfo":{"email":null,"surename":null}, "id_token":{"national_code":null,"email":null}}<sup>5</sup></td>
            <td rowspan="2"></td>
        </tr>
        <tr>
            <td>userInfoClaim</td>
            <td>Colection of string</td>
            <td>["email", "surename"]</td>
        </tr>
    </tbody>
</table>


<br/>
<blockquote dir="rtl">1. تمامی پارامترها باید به صورت <code>url encoded</code> در خروجی قرار گیرند.</blockquote>
<blockquote dir="rtl">2. می‌بایست به انتهای <code>baseUrl</code> مقدار <code>openidauthorize/</code> اضافه  شود.</blockquote>
<blockquote dir="rtl">3. این پارامتر در این مرحله همیشه مقدار ثابت <code>"code"</code> است و نیازی نیست به عنوان پارامتر ورودی متد تعریف شود.</blockquote>
<blockquote dir="rtl">4. در مورد <code>scope</code>ها <code>openid</code> حتما باید ارسال شود. بنابراین در صورتی که <code>openid</code> پاس داده نشد به صورت اتومات به لیست <code>scope</code>ها اضافه شود. همچنین <code>scope</code>ها باید با <code>space</code> به متصل شده و تحت یک رشته  ارسال شوند.</blockquote>
<blockquote dir="rtl">5. به ساختار خروجی دقت شود:
    <ul dir="rtl">
        <li>خروجی این دو پارامتر در یک پارامتر قرار می‌گیرد</li>
        <li><code>claim</code>های درخواست داده شده به عنوان نام فیلد در <code>JSON</code> قرار می‌گیرند و مقدار آن‌ها برابر با <code>null</code> می‌باشد</li>
        <li>در صورتی که برای هر کدام از موارد <code>idTokenInfoClaim</code> یا <code>userInfoClaim</code> پارامتری پاس داده نشد، خروجی باید به صورت <code dir="ltr">{"id_token":{}, "userinfo":{...}}</code> و یا <code  dir="ltr">{"id_token":{...}, "userinfo":{}}</code> باشد.</li>
    </ul>
</blockquote>
<br/>




**<p dir="rtl">نمونه خروجی:</p>**
```bash
https://demo.authin.ir/openidauthorize?client_id=49176ac0-a969-4158-ad40-9db0180e2fcb&response_type=code&redirect_uri=https%3A%2F%2Fexample.com%2Fcallback&scope=openid%20profile&state=xyzABC123&claims=%7B%22userinfo%22%3A%7B%22email%22%3Anull%2C%22surename%22%3Anull%7D%2C%22id_token%22%3A%7B%22national_code%22%3Anull%2C%22email%22%3Anull%7D%7D
```
<br/>
<br/>





**<h2 id="get_token" dir="rtl">2. دریافت توکن</h2>**
<p dir="rtl">دریافت توکن با توجه به توضیحات <a href="https://github.com/authiniam/authin-doc#%D9%85%D8%B1%D8%AD%D9%84%D9%87-%D8%AF%D9%88%D9%85">Authorization Code Flow (مرحله دوم)</a> می‌بایست درخواست توکن با استفاده از مکانیزم <code>POST</code> و به صورت <code>x-www-form-urlencoded</code> به <code>Token Endpoint</code> ارسال شود:</p>

| <span>نام پارامتر ورودی</span>      | <span>نوع داده</span> | <span>نمونه ورودی</span>                             |<span>اجباری</span>
| ------------------------------------- | :-------------------: | ----------------------------------------------------- | :---------------:
| baseUrl                               | String                | "https://demo.authin.ir"                              | ✔️
| clientId                              | String                |   "49176ac0-a969-4158-ad40-9db0180e2fcb"              | ✔️
| clientSecret                          | String                |   "1eafa4fc644c04ca8298c7e51e77c43fa36f50d23457..."   | ✔️
| redirectUri                           | String                |    "https://example.com/callback"                     | ✔️
| grant_type<sup>*</sup>                | String                |  "authorization_code"                                 | ✔️
| code                                  | String                | "0b89898489da4d63838c284442b90fa1"                    | ✔️

<br/>
<blockquote dir="rtl">* این پارامتر در این مرحله همیشه مقدار ثابت <code>"authorization_code"</code> است و نیازی نیست به عنوان پارامتر ورودی متد تعریف شود.</blockquote>
<br/>

**<p dir="rtl">نمونه درخواست:</p>**

```bash
curl --request POST \
  --url 'https://demo.authin.ir/api/v1/oauth/token' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data client_id=49176ac0-a969-4158-ad40-9db0180e2fcb \
  --data client_secret=1eafa4fc644c04ca8298c7e51e77c43fa36f50d23457... \
  --data redirect_uri=https://example.com/callback \
  --data grant_type=authorization_code \
  --data code=0b89898489da4d63838c284442b90fa1
```

**<p dir="rtl">نمونه خروجی:</p>**

```json
{
    "id_token": "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxIn0.rNjxxxxxxxxxxbbc",
    "access_token": "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxCJ9.glhxxxxxxxxxxzlI",
    "refresh_token": "fwqxxxxxxxxxxK9s",
    "token_type": "Bearer",
    "expires_in": 3600
}
```
<p dir="rtl">با توجه به زبان مقصد بهتر است جواب <code>JSON</code> دریافتی به مدل <code>deserialize</code> شود.</p>
<br/>
<br/>





**<h2 id="get_pub_key" dir="rtl">3. دریافت لیست گواهی‌های دیجیتال</h2>**
<p dir="rtl">دریافت لیست گواهی‌های دیجیتال به منظور اصالت‌سنجی امضای دیجیتال صورت می‌گیرد. با توجه به توضیحات <a href="https://github.com/authiniam/authin-doc#%D8%A7%D8%B5%D8%A7%D9%84%D8%AA%D8%B3%D9%86%D8%AC%DB%8C-%D8%A7%D9%85%D8%B6%D8%A7%DB%8C-%D8%AF%DB%8C%D8%AC%DB%8C%D8%AA%D8%A7%D9%84">مرحله اصالت‌سنجی امضای دیجیتال</a> می‌بایست یک درخواست  با استفاده از مکانیزم <code>GET</code> به شرح زیر ارسال شود:</p>

<br/>

|  <span>نام پارامتر ورودی</span>  | <span>نوع داده</span>    | <span>نمونه ورودی</span>                                 | <span>اجباری</span> |
| --------------------------------- |:------------------------: | --------------------------------------------------------- | :---:
| baseUrl                           | String                    | "http://demo.authin.ir"                                  | ✔️
</br>

**<p dir="rtl">نمونه درخواست دریافت لیست گواهی‌های دیجیتال:</p>**
```bash
curl --request GET 'http://demo.authin.ir/api/v1/keys'
```

**<p dir="rtl">نمونه پاسخ:</p>**

```json
{
    "keys": [
        {
            "kty": "RSA",
            "use": "SIGNATURE",
            "alg": "RS256",
            "kid": "key_id",
            "n": "seCxxxxxxxxxxCNs",
            "e": "AQAB"
        }
    ]
}
```
<p dir="rtl">با توجه به زبان مقصد بهتر است جواب <code>JSON</code> دریافتی به مدل <code>deserialize</code> شود.</p>
<br/>
<br/>


**<h2 id="validate_token" dir="rtl">4. اصالت‌سنجی و تجزیه توکن</h2>**
<p dir="rtl">اصالت‌سنجی توکن می‌بایست با توجه به مراحل ذکر شده در قسمت <a href="https://github.com/authiniam/authin-doc#%D8%A7%D8%B5%D8%A7%D9%84%D8%AA%D8%B3%D9%86%D8%AC%DB%8C-%D8%AA%D9%88%DA%A9%D9%86">اصالت‌سنجی توکن</a> صورت پذیرد. متد مورد نظر پارامترهای زیر را دریافت کرده و سپس اقدام به بررسی اصالت و صحت‌سنجی توکن مربوطه می‌کند. در صورتی که مراحل فوق به درستی ارزیابی شده‌باشند توکن را تجزیه کرده و به عنوان خروجی باز می‌گرداند:</p>

|  <span>نام پارامتر ورودی</span>  | <span>نوع داده</span>    | <span>نمونه ورودی</span> | <span>اجباری</span>
| --------------------------------- |:------------------------: | ----- | :---: |
| token                             | String                    | "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxCJ9.glhxxxxxxxxxxzlI"| ✔️
| jwks                              | Object                    |   { "keys": [ { "kty": "RSA", "use": "SIGNATURE", "alg": "RS256", "kid": "key_id", "n": "seCxxxxxxxxxxCNs", "e": "AQAB" } ] }| ✔️
| issuer                            | String                    |   "https://www.authin.ir"| ✔️
| audience                          | String                    |    "49176ac0-a969-4158-ad40-9db0180e2fcb"| ✔️
</br>

**<p dir="rtl">نمونه تجزیه شده Access Token:</p>**
```json
Header:
{
  "typ": "JWT",
  "alg": "RS256"
}

Payload:
{
  "token_type": "access_token",
  "iss": "https://<authin_idp_address>",
  "sub": "YOUR_USER_ID",
  "aud": "YOUR_CLIENT_ID",
  "exp": 1596475389,
  "iat": 1596471789,
  "scope": "profile",
  "typ": "JWT"
}
```

<br/>
<blockquote dir="rtl">- نحوه اصالت‌سنجی و صحت‌سنجی توکن‌های مختلف با یکدیگر تفاوت دارند، بنابراین می‌بایست با توجه به <code>token_type</code> هر توکن را به روش خاص خود بررسی نمود. لذا باید برای سه نوع 
<a href="https://github.com/authiniam/authin-doc#%D8%A7%D8%B5%D8%A7%D9%84%D8%AA%D8%B3%D9%86%D8%AC%DB%8C-access-token">Access Token</a>، 
<a href="https://github.com/authiniam/authin-doc#%D8%A7%D8%B5%D8%A7%D9%84%D8%AA%D8%B3%D9%86%D8%AC%DB%8C-id-token">Id Token</a> و 
<a href="https://github.com/authiniam/authin-doc#%D8%A7%D8%B5%D8%A7%D9%84%D8%AA%D8%B3%D9%86%D8%AC%DB%8C-logout-token">Logout Token</a>
 مکانیزم صحت‌سنجی جداگانه توسعه داده شود.</blockquote>
<blockquote dir="rtl">- با توجه به داینامیک بودن پارامترهای داخل توکن بهتر است نتیجه خروجی  به صورت مدل <code>JSON</code> برگردانده شود.</blockquote>
<br/>
<br/>




**<h2 id="refresh_token" dir="rtl">5. به روز رسانی توکن (Refresh Token)</h2>**
<p dir="rtl">با توجه به توضیحات قسمت  <a href="https://github.com/authiniam/authin-doc#%D8%A8%D9%87-%D8%B1%D9%88%D8%B2-%D8%B1%D8%B3%D8%A7%D9%86%DB%8C-%D8%AA%D9%88%DA%A9%D9%86-refresh-token">به روز رسانی توکن</a> (همانند بخش <a href="#get_token">دریافت توکن</a>) جهت دریافت توکن جدید باید می‌بایست درخواست <code>Refresh Token</code> با استفاده از مکانیزم <code>POST</code>  و به صورت <code>x-www-form-urlencoded</code> به <code>Token Endpoint</code> ارسال شود:</p>

|  <span>نام پارامتر ورودی</span>  | <span>نوع داده</span>    | <span>نمونه ورودی</span>                             |‌ <span>اجباری</span>
| --------------------------------- |:------------------------: | ----------------------------------------------------- | :---:
| baseUrl                           | String                    | "https://demo.authin.ir"                              | ✔️
| clientId                          | String                    |   "49176ac0-a969-4158-ad40-9db0180e2fcb"              | ✔️
| clientSecret                      | String                    |   "1eafa4fc644c04ca8298c7e51e77c43fa36f50d23457..."   | ✔️
| grant_type<sup>*</sup>            | String                    |  "refresh_token"                                      | ✔️
| refresh_token                     | String                    | "fwqxxxxxxxxxxK9s"                                    | ✔️

<br/>
<blockquote dir="rtl">* این پارامتر در این مرحله همیشه مقدار ثابت <code>"refresh_token"</code> است و نیازی نیست به عنوان پارامتر ورودی متد تعریف شود.</blockquote>
<br/>

**<p dir="rtl">نمونه درخواست:</p>**

```bash
curl --request POST \
  --url 'https://demo.authin.ir/api/v1/oauth/token' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data client_id=49176ac0-a969-4158-ad40-9db0180e2fcb \
  --data client_secret=1eafa4fc644c04ca8298c7e51e77c43fa36f50d23457... \
  --data grant_type=refresh_token \
  --data refresh_token=fwqxxxxxxxxxxK9s
```

**<p dir="rtl">نمونه پاسخ:</p>**

```json
{
    "id_token": "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxIn0.rNjxxxxxxxxxxbbc",
    "access_token": "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxCJ9.glhxxxxxxxxxxzlI",
    "refresh_token": "fwqxxxxxxxxxxK9s",
    "token_type": "Bearer",
    "expires_in": 3600
}
```
<p dir="rtl">با توجه به زبان مقصد بهتر است جواب <code>JSON</code> دریافتی به مدل <code>deserialize</code> شود.</p>
<br/>
<br/>




**<h2 id="logout" dir="rtl">6. خروج و تولید Logout Url</h2>**
<p dir="rtl">با توجه به توضیحات بخش  <a href="https://github.com/authiniam/authin-doc#rp-initiated-logout">RP-Initiated Logout</a> نیاز است به منظور خروج کاربر از سامانه احراز هویت و همچنین خروج از دیگر سامانه‌های مربوطه، پس از اینکه فرآیند خروج کاربر از سامانه RP انجام گرفت، کاربر به آدرس صفحه خروج سامانه آتین هدایت شود. روش تولید آدرس خروج به شرح زیر است:</p>

|  <span>نام پارامتر ورودی</span>  | <span>نوع داده</span>| <span>نمونه ورودی</span>                             | <span>نمونه پارامتر در خروجی<sup>1</sup></span> | <span>اجباری</span> |
| --------------------------------- |:--------------------: | ----------------------------------------------------- | ------------------------------------------------- | :-------------------:
| baseUrl                           | String                | "https://demo.authin.ir"                              | "https://demo.authin.ir/logout"<sup>2</sup>       | ✔️
| id_token_hint                     | String                | "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxIn0.rNjxxxxxxxxxxbbc"  | بدون تغییر                                       |
| post_logout_redirect_uri          | String                | "https://example.com/postLogout"                      | بدون تغییر                                       |
| state                             | String                | "xyzABC123"                                           | بدون تغییر                                       |
</br>

<br/>
<blockquote dir="rtl">1. تمامی پارامترها باید به صورت <code>url encoded</code> در خروجی قرار گیرند.</blockquote>
<blockquote dir="rtl">2. می‌بایست به انتهای <code>baseUrl</code> مقدار <code>logout/</code> اضافه  شود.</blockquote>
<br/>

**<p dir="rtl">نمونه خروجی:</p>**

```bash
https://demo.authin.ir/logout?id_token_hint=eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxIn0.rNjxxxxxxxxxxbbc&post_logout_redirect_uri=https%3A%2F%2Fexample.com%2FpostLogout&state=xyzABC123
```
</br>
</br>





**<h2 id="user_info" dir="rtl">7. دریافت اطلاعات کاربر</h2>**
<p dir="rtl">برای دریافت اطلاعات پروفایل کاربر باید با استفاده از مکانیزم <code>GET</code> یک درخواست به <code>UserInfo Endpoint</code> به شرح زیر ارسال کرد:</p>

|  <span>نام پارامتر ورودی</span>  | <span>نوع داده</span>    | <span>نمونه ورودی</span>                                 | <span>اجباری</span> |
| --------------------------------- |:------------------------: | --------------------------------------------------------- | :---:
| baseUrl                           | String                    | "https://demo.authin.ir"                                  | ✔️
| access_token                      | String                    |   "eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxCJ9.glhxxxxxxxxxxzlI"    | ✔️
</br>

**<p dir="rtl">نمونه درخواست:</p>**
```bash
curl -H "Authorization: Bearer eyJxxxxxxxxxxiJ9.eyJxxxxxxxxxxCJ9.glhxxxxxxxxxxzlI" \
https://demo.authin.ir/api/v1/oauth/userinfo
```

**<p dir="rtl">نمونه پاسخ:</p>**

```json
{
    "sub": "YOUR_USER_ID",
    "name": "YOUR_FULL_NAME",
    "preferred_name": "YOUR_PREFERRED_USERNAME",
    "given_name": "YOUR_GIVEN_NAME",
    "family_name": "YOUR_FAMILY_NAME"
}
```
<p dir="rtl">با توجه به زبان مقصد بهتر است جواب<code>JSON</code> دریافتی به مدل <code>deserialize</code> شود.</p>