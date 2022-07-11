# Security Assignment 4 - The Black Hat Professional.
## Deliverable Description:
For this assignment, I created a Laravel application that allows the user to enable/disable two-factor authentication. This authentication can be done through a QR-code that is generated when 2FA is enabled and scanned with an authenticator app - for eg, Google Authenticator. This creates one time passwords for the user to use for authenticated login. However, if the user does not have their cellphone with them to get the single-use code, they can use one of the one-time use recovery codes generated along with the QR. These recovery codes keep updated themselves after a single use.

## Why I chose 2FA:
I went through the provided Notion page for security for inspiration and decided to implement Two-factor authentication since I personally use it myself a lot. It helped me understand the basic concept of implementing two factor authentication. Also, since the Black Hat Professionals focus on accessing information instead of damaging or destroying anything, two-factor authentication seemed the right choice because if a password is compromised, it is not enough for the hacker to gain access to any information without the second factor ([TechWeb, Boston University](https://www.bu.edu/tech/support/information-security/why-use-2fa/#:~:text=2FA%20is%20essential%20to%20web,a%20password%20alone%20is%20useless.))

## Implementation tool:
To implement this, I used Laravel's frontend agnostic authentication backend implementation Fortify. This means that Fortify implements the backend features for authentication without influencing the front-end. To guide me, I used tutorials on YouTube and Laravel's UI repository. 
### [Laravel UI](https://github.com/laravel/ui) 
### [Laravel Documentation](https://laravel.com/docs/9.x/fortify)

### The installation steps were as follows:
### 
1. Creating a Laravel app.
2. Installing Fortify using Laravel's documentation.
3. Implementing the front-end that requests fortify's authentication routes.

### 
Since Fortify doesn't implement the front-end, I combined it with my own. To do that, I used Laravel's UI repository on Github.
Fortify has in-built authentication routes that receive requests from the user-interface the developer creates.

###
You can see these routes by running `php artisan route:list` 
![image](https://user-images.githubusercontent.com/70516855/178314324-bb85c22f-92d1-4a8d-b99d-0d2f6c6d3cde.png)

### 
The features provided by laravel fortify for authentication are under the `config\fortify.php` file. 
![image](https://user-images.githubusercontent.com/70516855/178316195-20447b48-55c6-49b6-985b-c86f219b101c.png)

### 
The actions takes for these features are described under `App\Actions\Fortify`. We use the `boot()` function under `App\Providers\FortifyServiceProvider` to load the views for the services provided.

### 
For two-factor authentication specifically - Fortify creates the `AddTwoFactorColumnstoUserTables`
![image](https://user-images.githubusercontent.com/70516855/178317833-f5555067-4201-44ef-b72d-b16afbe76428.png)

### 
For this application, the home page is the route that holds the QR-code and recovery codes. The home page is accessible to only authenticated/verified user.
![image](https://user-images.githubusercontent.com/70516855/178320197-e10ccdb6-8279-4dd1-a0e4-9c1bd21abd2d.png)

### 
To make sure that the 2FA is enabled/disabled by authenticated users, it is required to confirm your password before making changes to the 2FA settings.
![image](https://user-images.githubusercontent.com/70516855/178320774-ac924d3e-9369-4cb9-b7a4-d7dcfc73b60a.png)
### 
One the user is verified and turned on 2FA, it can be seen in the database:
![image](https://user-images.githubusercontent.com/70516855/178321165-7579dc40-2fb0-44bc-9729-894a0cf3749e.png)
