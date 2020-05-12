# Welcome to the Lab-App-1 wiki!

The Lab App 1 is firebase authentication app through which we can signup and login into our account.we can also add profile related information to the firebase database and once we have logged into our account we can get that information in profile Activity

The app consists of following Activities.

# 1) Splash Screen
# 2) Login Screen
# 3) Signup Screen
# 4) Profile Screen


# 1) SplashActivity

The first and foremost activity is splash screen where we display image with app label below it. In splash activity we check for user in such a way that if a user has already logged in to his/her account then we go to his profile activity otherwise we show the login page so that user can first login into the account.

![SplashActivity](https://user-images.githubusercontent.com/22380342/81633847-1aa6dd00-9427-11ea-8fb9-ea5858faa736.JPG)

# 2) LoginActivity

The login activity is used to get the credentials from the user and check in the firebase authentication for that credentials if those credentials are matched in the firebase we will check for email verification that this email is verified by the user or not.if the email is not verified we will send email verification link to the account otherwise we will show that user his/her profile activity.

![LoginActivity](https://user-images.githubusercontent.com/22380342/81633844-1a0e4680-9427-11ea-8d3c-c8c3f0f1eb5c.JPG)

# 3) SignupActivity

The SignupActivity is used to signup the user by the information he has provided in the form. the form will take his name,gender,university,branch and one image. once the user has provided this information we will create an account for him and send verification link to the email address the user has provided. beside this we will upload the user profile picture into the firestorage and profile information into the firebase real-time database.

![SignupActivity](https://user-images.githubusercontent.com/22380342/81633845-1a0e4680-9427-11ea-8078-c3cb7bd086df.JPG)

# 4) ProfileActivity

Once user successfully logged in to his/her account then we will display his account information in the profile activity
the profile activity also have one login button in the bottom of the screen which is used to logout from the account.and when user clicks on that button the user account is signout from the firebase authentication and login activity is again displayed to the user.

![WelcomeActivity](https://user-images.githubusercontent.com/22380342/81633848-1b3f7380-9427-11ea-9c63-9b5caca36dd3.JPG)

# Code Screenshots:



![8](https://user-images.githubusercontent.com/22380342/81633833-167abf80-9427-11ea-9f48-4581b313db4a.JPG)

![9](https://user-images.githubusercontent.com/22380342/81633837-17abec80-9427-11ea-8cbe-9aa62da872b0.JPG)

![10](https://user-images.githubusercontent.com/22380342/81633839-18448300-9427-11ea-97b1-eb6e2c7ecfb8.JPG)

![11](https://user-images.githubusercontent.com/22380342/81633842-18dd1980-9427-11ea-895b-5cbf852db450.JPG)

![12](https://user-images.githubusercontent.com/22380342/81633843-1975b000-9427-11ea-8aa4-6e665d6c05d4.JPG)

![1](https://user-images.githubusercontent.com/22380342/81633851-1b3f7380-9427-11ea-90d3-9b15d8a25b21.JPG)

![2](https://user-images.githubusercontent.com/22380342/81633854-1bd80a00-9427-11ea-8a5a-e6cb48ff769e.JPG)

![3](https://user-images.githubusercontent.com/22380342/81633855-1c70a080-9427-11ea-9ec5-b4ff9c6b08db.JPG)

![4](https://user-images.githubusercontent.com/22380342/81633856-1d093700-9427-11ea-97ff-0cc8d11a8211.JPG)

![5](https://user-images.githubusercontent.com/22380342/81633859-1da1cd80-9427-11ea-8498-96582efa45de.JPG)

![6](https://user-images.githubusercontent.com/22380342/81633863-1e3a6400-9427-11ea-96c1-7bd83b26f6bd.JPG)

![7](https://user-images.githubusercontent.com/22380342/81633864-1ed2fa80-9427-11ea-9330-3f4948303c68.JPG)


