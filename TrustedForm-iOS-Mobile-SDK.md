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

6. SDK has to be initialized using `.configure(appId:accessToken:)` method, preferably in the app's `AppDelegate.application(_:didFinishLaunchingWithOptions:)` method.
```
TrustedForm.default.configure(appId: "com.activeprospect.app", accessToken: "your TrustedForm token goes here")
```

7. Create a certificate on the first step of your form, you'll need it for all SDK methods and `TrustedFormView`:

7.1. Import TrustedForm module:
```
import TrustedForm
```

7.2. Send the certificate request, e. g.:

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

8. Add `TrustedFormView` to the last step of your form, either by code or in the storyboard/xib by setting `Custom Class`:
![image.png](https://user-images.githubusercontent.com/79461692/109548668-391cb880-7acd-11eb-88a6-7ad3aa0d40d0.png)
9. Initialize `TrustedFormView` with the certificate:
```
self?.trustedFormView.initialize(with: certificate)
```
After successful initialization `TrustedFormView` will display "consent text" you provided when creating the certificate.

10. That's it for the basic usage!

## Specifying sensitive fields
If a field in the form may contain sensitive data, you can use `isSensitive` extension for `UIView` provided by the library. It will notify the SDK to censor the content of the field on screenshots taken by the TrustedForm Mobile SDK.

Example usage:
```
emailTextField.isSensitive = false
```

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

## TrustedFormView Methods and Fields

| Method/Field | Description |
|--|--|
| `initialize(with: Certificate)` | `initialize` is used to assign a certificate object to `TrustedFormView`. Consent text that is shown on widget is taken from this `Certificate`. |
| `isCheckboxOn: Bool` | Current state of the checkbox (checked/unchecked). Read only. |
| `isCheckboxRequired: Bool` | `isCheckboxRequired` can be used to display/hide the optional consent checkbox. The consent checkbox embedded in the `TrustedFormView` is visible by default. When the checkbox is visible, `Submit` button will appear in a disabled state, and the user will not be able to submit the form until they opt in by ticking the consent checkbox. If explicit opt-in is not required from the user, you can hide the consent checkbox and prevent it from blocking the `Submit` button by setting `isCheckboxRequired` to `false`. |
| `isSubmitEnabled: Bool` | `isSubmitEnabled` can be used by app developers to disable the `Submit` button, e. g. when a form is not filled with valid values yet. |
| `delegate: TrustedFormViewDelegate` | A delegate with one method: `submitTapped` - used to observe `Submit` button's `tap` event. |

# TrustedFormView Events

The SDK automatically records the following interactions with the TrustedFormView (and adds them to the `Certificate`):

| Event | Description |
|--|--|
| opt-in | Recorded every time the consent checkbox is checked. |
| opt-out | Recorded every time the consent checkbox is unchecked. |
| form-submitted | Recorded when the form is submitted. |

---

# Automatic tracking of form interaction

TrustedForm Mobile SDK tracks user activity on a selected form. We identify following user actions:

| User Action | Parameters Logged |
|--|--|
| [tap](#trustedform.tap)| `x` position, `y` position, tapped controls `id` |
| [focus](#trustedform.focus)| focused controls `id`|
| [input changed](#trustedform.input-changed) | `id` of the control, new `value` |

### trustedform.tap

After user taps on an interactive view, e.g. a button - an event is sent with view's `id` and touch `x,y` position on screen.

### trustedform.focus

After focus is switched to a different control, an event is sent with view's `id`.

### trustedform.input-changed

When user edits control's content, e.g. text field input - an event is sent with control's `id` and the new value.

## Additional events
| Event | Details |
|--|--|
| `Consent visible` | recorded when consent language becomes visible to the user |
| `Consent hidden` | recorded when consent language disappears from the users view |

## Configuring TrustedForm events tracking
To enable tracking you'll need to specify a `Certificate` that the events should be tracked for. We've provided the `startTracking` method for this purpose. `startTracking` is meant to be invoked when a form is presented to the user. To disable tracking `stopTracking` method should be invoked, usually after user's interaction with the form is finished and it's no longer visible.

Here's an example of basic tracking setup:

```
class DemoViewController: UIViewController {
    
    private var certificate: Certificate? = nil
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        TrustedForm.default.createCertificate(consentText: "consent text...") { [weak self] (result) in
            switch result {
            case let .success(certificate):
                self?.certificate = certificate
                
                TrustedForm.default.startTracking(for: certificate)
            case .failure(_):
                break
            }
        }
    }

    private func formSubmitted() {
        if let certificate = self.certificate {
            TrustedForm.default.stopTracking(for: certificate)
        }
    }
}

```
---

# TrustedForm.default Singleton

| Method | Description |
|--|--|
| configure(appId:) | Initialization method for the SDK, we recommend to invoke it in `application(_, didFinishLaunchingWithOptions:)` method of `AppDelegate`. |
| createCertificate(consentText:) | Initialize a new, empty `Certificate` -   it's required for all other methods of the SDK. |
| addScreenshot(to:)| Take a screenshot of the user's viewport and attach it to a `Certificate`. Screenshots will be removed from the user’s device after they have been sent over the API. |

# TrustedFormView Customization 

Several customization options are available for TrustedFormView to allow developers to adjust it's look to the color scheme of their apps.

## TrustedFormView Anatomy

![TrustedFormWidgetAnatomy](https://user-images.githubusercontent.com/79461692/138515117-f1376bd2-3408-4545-afdf-5fd062be677b.png)

1. Consent Background
2. Consent Checkbox
3. Consent Text
5. Submit Button
6. Submit Button Text

## Customizable properties

| Property | Description |
|--|--|
| `consentBackgroundColor` | Changes the color of consent background (1) |
| `consentTextColor` | Changes the color of consent text (3) |
| `consentBorderColor` | Changes the color of the border around consent text (1) |
| `submitButtonColor` | Changes the background color of the main button (4) |
| `submitButtonDisabledColor` | Changes the color for main button's disabled state (4) |
| `submitButtonTitleColor` | Changes the color of main button's text (5) |
| `submitButtonTitle` | Changes main button's label (5) |
| `submitButtonFont` | Changes the font of main button's label (5) |
| `submitButtonCornerRadius` | Changes the corner radius of main button (4) |
| `submitButtonHeight` | Changes the height of main button (4) |
| `consentTextFont` | Changes the font of consent text (3) |
| `consentTextPosition` | Changes the position of Consent view (1) in relation to Submit Button (4). |
| `isConsentBorderVisible` | Changes the visibility of Consent view (1) border. |

## Example
Below you can find an example of fully customized widget:

```         
trustedFormWidget.consentBackgroundColor = UIColor.white
trustedFormWidget.consentTextColor = UIColor.black
trustedFormWidget.consentBorderColor = UIColor.black
trustedFormWidget.submitButtonColor = UIColor.black
trustedFormWidget.submitButtonDisabledColor = UIColor.green
trustedFormWidget.submitButtonTitleColor = UIColor.white
trustedFormWidget.submitButtonTitle = "Ok"
trustedFormWidget.submitButtonFont = UIFont.systemFont(ofSize: 16.0, weight: .bold
trustedFormWidget.submitButtonCornerRadius = 8.0
trustedFormWidget.submitButtonHeight = 44.0
trustedFormWidget.consentTextFont = UIFont.systemFont(ofSize: 10.0)
trustedFormWidget.consentTextPosition = TrustedFormView.ConsentPosition.bottom
trustedFormWidget.isConsentBorderVisible = false
```

## Limitations
In order to prevent un-readable text and low contrast color compositions library tries to sanitize provided custom colors by calculating contrast difference between them. They are checked within two separate groups:
1. Consent text color and consent background color
2. "Submit" button text color and "Submit" button background color

Contrast ratio greater than <b>4.0</b> is required. If it's lower than that widget falls back to default colors.
You can check contrast ratio between two colors using this page: https://contrast-ratio.com.

---

