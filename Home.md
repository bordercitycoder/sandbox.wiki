Welcome to the code-samples wiki!

_Note: This project was impacted by my trying to move to AndroidX libs. I had issues with the Android jetifier and Butterknife. Everything is building now. I'm currently using Android Studio Canary 3.5_

## 1. login code

The code under the login package is a very basic example of an activity with a presenter.
This code contains no injection or 3rd party libs. Only a fragment, interface and plain java presenter.

![](https://github.com/bordercitycoder/code_samples/blob/master/wiki_images/login_code.png?raw=true)


![](https://github.com/bordercitycoder/code_samples/blob/master/wiki_images/login.gif?raw=true)






## 2. member_list code

This code is my first attempt at using Android ViewModel class and MVVM paradigm.  Again very basic.  No tests just yet.  I have not used DataBinding yet. 

I created a stub endpoint using **AWS API Gateway** and make a call to that api with using **RetroFit**.  That GET returns stub JSON with first_name, last_name and street_address fields.  This is my stub Member object for now. 

After the call I just show the three rows in a Recycler View on a Fragment. I'm using **ButterKnife** for view binding.

My hope is that DataBinding will help in moving some responsibilities or logic out of the Fragment.  When using MVP I try to keep all logic in the Presenter and make calls back to the View.  The View would just do Android Framework calls.  With the Member list code, I have some IF logic in the view for showing and hiding ui views. I would like to get that out. 

![](https://github.com/bordercitycoder/code_samples/blob/master/wiki_images/MemberListMvvM.png?raw=true)









