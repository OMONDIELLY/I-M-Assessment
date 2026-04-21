## API TESTING

    TC1  - Verify that response time for the endpoint to be below 3000ms.

    TC2 -  Verify that endpoint returns success i.e status 200.

    TC3 -  Verify that endpoint returns valid age i.e dob against system date.

    TC4 -  Verify that  response body all expected keys.
    
    TC5 -  Verify that uuid in response is unique.



Expected Status codes

Status code 200 - 
Validation points - 

i. Response body i.e age and date returned
ii. Response body i.e  valid email format returned



    Pseudo Script:
    TC1  - Verify that response time for the endpoint to be below 3000ms:

    pm.test('Verify Response time for the endpoint < 3000ms (SLA)', () => pm.expect(pm.response.responseTime).to.be.below(3000));

    TC2  - 'Verify that endpoint returns succes status is 200
    pm.test('Verify that endpoint returns succes status is 200',() =>pm.expect(pm.response.code).to.eql(200))

    pm.test('Verify that the response contains all expected keys' () =>   pm.expect(body).to.have.all.keys('results', 'info'));

    pm.test('Verify that the response contains date of birth', () =>   pm.expect(body.results[3]).to.have.all('dob'));

    pm.test('Verify that the response contains the expected keys in results', () =>   pm.expect(body.results[0]).to.have.all.keys('gender', 'name', 'location', 'email',    'login', 'dob', 'registered', 'phone', 'cell', 'id', 'picture', 'nat'));

    pm.test('uuid in login is alphanumeric 12-30 chars', () =>pm.expect(body.login).to.match(/^[A-Z0-9]{12,30}$/));


    pm.test('Verify that valid email format is returned', () =>
   pm.expect(body.email).to.match(/^[\w-]+(\.[\w-]+)*@([\w-]+\.)+[a-zA-Z]{2,7}$/));


   ![samplerun](image-1.png)

## CODING TASK

def emailValidator(email){
if(email!=null) return "please enter your email address

}




## UI TESTING
 *Functional test cases
 1. Verify that email and password fields are navigable
 2. Verify that user login request is processed within defined SLA i.e 3secs
 3. Verify password input is validated for security features 
 4. Verify login button is active/response on click
 5. Verfiy that user login is successfull where email and password input are valid


  *Negative test cases
1. Verify that invalid email address input is restricted
2. Verify that invalid password input is restricted
3. Verify that user log in is restricted where password/email is invalid


*3 Possible bugs
Bug Id 1 - Login button is unresponsive on user click action
Bug Id 2-  User email input is not validated against key tag i.e @
Bug Id 3 - User email input is violating maximum characters requirement


Automation Approach

1. Write a BBD scenario/s around the login feature
2. Break down the scenarios into executable modules ie classes and methods around the key scenarios. i.e Valid credentials/Invalid credentials

3. Develop a test framework that separtes page objects and test methods - POM framework
4. Write Login page class and methods to mimick user action i.e  email and password,button click
5. Write LoginPageTest class to test user actions defined in the page objects class



## BUG REPORT
### Complete Bug report

[Bug id 12345]-Login button is unresponsive on user click action

[Test Case]-Verify user can log in successfully

[Env]-UAT
[Repro steps]

            -Input valid email address in the email field
             - Input valid password in the password field
             - Click login button



### Identifying the rootcause

1. Review the service logs and corebanking logs i.e grep for request and response payloads using the ids of transactions completed in core banking.

2. Query the transactions DB to review which records were persisted and check for possible duplicates/retries using the transction IDs from the service

2. Review the sevice logs to validate no connection timeouts occured while service is writing to recon DB
### Specific checks to perform

1. Analyse service logs to verify that transaction ids hitting core banking and the recon DB have maintained uniquenness end to end


2. Analyse the recon report to verify that it is reading from the same transactions DB




