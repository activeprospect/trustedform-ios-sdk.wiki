---

# Quick start guide

Minimal iOS SDK: 11.0

1. Install cocoapods (https://guides.cocoapods.org/using/getting-started.html).
2. Add those lines at the top of your Podfile:
```
source 'https://cdn.cocoapods.org/'
source 'https://github.com/activeprospect/trustedform-ios-specs.git'
```
3. Add TrustedForm pod to your target:
```
pod 'TrustedForm'
```
Your Podfile may look like this for example:
```
source 'https://cdn.cocoapods.org/'
source 'https://github.com/activeprospect/trustedform-ios-specs.git'

platform :ios, '11.0'
use_frameworks!

target 'TrustedFormDemo' do
  pod 'TrustedForm'
end
```
4. Run `pod repo update`.
5. Run `pod install`.

6. Create a certificate on the first step of your form, you'll need it for all SDK methods and `TrustedFormView`:

6.1. Import TrustedForm module:
```
import TrustedForm
```

6.2. Send the certificate request, e. g.:

```
TrustedForm.default.createCertificate(consentText: "Your consent text here...") { [weak self] (result) in
            switch result {
            case let .success(certificate):
                self?.certificate = certificate
            case .failure(_):
                break
            }
        }
``` 

7. Add `TrustedFormView` to the last step of your form, either by code or in the storyboard/xib by setting `Custom Class`:
![](https://user-images.githubusercontent.com/79461692/109548668-391cb880-7acd-11eb-88a6-7ad3aa0d40d0.png)

8. Initialize `TrustedFormView` with the certificate:
```
self?.trustedFormView.initialize(with: certificate)
```
After successful initialization `TrustedFormView` will display "consent text" you provided when creating the certificate.

9. That's it for the basic usage!

---

# TrustedFormView Class

The `TrustedFormView` class represents a self-contained view that can be included on a form in your app.

## TrustedFormView UI elements

When added to the form, `TrustedFormView` view will contain the following UI elements:
* Consent language - the consent text displayed to the user viewing the form
* Consent checkbox - used to capture active opt-in from the user
* Submit button - used to submit the form
* TrustedForm icon - displays a tooltip with additional information about TrustedForm to the user

## Taking screenshots with the TrustedFormView
Once integrated with the form, `TrustedFormView` will automatically take screenshots of some of the user’s interactions with the form, and attach them to the `Certificate`.

Screenshots are taken automatically:
* When the TrustedForm certificate is created
* When the user has ticked/unticked the consent checkbox
* When the user has pressed the submit button

## TrustedFormView Events

The TrustedFormView automatically records the following user interactions and documents them on the `Certificate`:

| Event | Description |
|--|--|
| opt-in | Recorded every time the consent checkbox is checked. |
| opt-out | Recorded every time the consent checkbox is unchecked. |
| form-submitted | Recorded when the form is submitted. |

---

# TrustedForm.default Singleton

| Method | Description |
|--|--|
| configure(appId:) | Initialization method for the SDK, we recommend to invoke it in `application(_, didFinishLaunchingWithOptions:)` method of `AppDelegate`. |
| createCertificate(consentText:) | Initialize a new, empty `Certificate` -   it's required for all other methods of the SDK. |
| addScreenshot(to:)| Take a screenshot of the user's viewport and attach it to a `Certificate`. Screenshots will be removed from the user’s device after they have been sent over the API. |
