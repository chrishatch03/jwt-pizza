# XCTest: How to test UI components in Apple Apps

## Topic and why I’m curious

I’ve been learning about Apple app development, so I’m curious to push what we've been learning about UI testing a bit further and learn how it's done in Xcode. XCTest provides a whole ton of tools for testing not only UI but also unit testing. For this assignment, I'm mostly curious about interface tests that can launch an app, find controls, tap and type like a person, and decide whether the result is right. That sounds useful and also potentially tricky. I wanted to understand what Apple’s testing tools can verify, and how that work fits into a build pipeline.

## How I researched it

I read Apple’s XCTest and Xcode documentation for test targets, UI automation, command-line runs, test reports, code coverage, and Xcode Cloud. I focused on a small 'login form' experiment where I used an XCTest UI test to enter valid and invalid input, then deliberately change the app’s visible response and check whether the test catches the change in app's behavior.

## State of the art

While reading I learned that Apple’s very own current recommendation is not to put every test in XCTest. Newer versions of Xcode prefer apple's new Swift Testing for new unit tests, while XCTest remains most useful for UI automation and performance tests. The two can both be used in a project together. For native apps, XCUITest gives a Swift-based way to launch and interact with the app through accessibility elements. They provide a lot of functionality that helps when testing cross-platform apps that can be used across apple devices. 

## Experiments and reproduction path

### The experiment in very simple terms

I made a tiny pretend app with a box for an email address and a **Continue** button. The tests I wrote open the app, types an email, presses the button, and checks the message that appears. If the email looks right, the app should say "Welcome." If it looks wrong, the app should ask for a valid email.

Then I changed the app so it says ***"Hello" instead of "Welcome," but I left the test's instructions the same. The app still opens, but the robot notices the message changed and reports that the check failed. That is the main idea: learning to use XCTest, and the outcome of this specific experiment is seeing how a test can catch a change that might confuse someone using the app, even when the app still builds. I also tried finding the button by its words and by a special name hidden behind the button, discovering XCTest syntax and learning what similarity it has to other testing frameworks.

### What I wanted to find out

Can the test spot a problem if the app still builds and opens, but shows the wrong message? I also wanted to see whether the test can still find the button after I change the words printed on it. The code and steps below let someone try both things. First, change the message and see whether the test catches it. Then, change the button’s words and compare finding it by those words with finding it by its special, steady name.

### Minimal test app

Create a new iOS App project in Xcode using SwiftUI, add the default UI Testing Bundle target, and replace the app view with this small form. The accessibility identifiers make the test independent of the button’s displayed wording.

```swift
import SwiftUI

struct ContentView: View {
    @State private var email = ""
    @State private var message = ""

    var body: some View {
        VStack(spacing: 16) {
            TextField("Email", text: $email)
                .accessibilityIdentifier("emailField")
                .textInputAutocapitalization(.never)
                .keyboardType(.emailAddress)

            Button("Continue") {
                message = email.contains("@") ? "Welcome" : "Enter a valid email"
            }
            .accessibilityIdentifier("continueButton")

            Text(message)
                .accessibilityIdentifier("statusMessage")
        }
        .padding()
    }
}
```

In the UI test target, use the app’s generated module name in place of `MyApp` if needed:

```swift
import XCTest

final class LoginFlowUITests: XCTestCase {
    func testValidEmailShowsWelcome() {
        let app = XCUIApplication()
        app.launch()

        let email = app.textFields["emailField"]
        XCTAssertTrue(email.waitForExistence(timeout: 5))
        email.tap()
        email.typeText("reader@example.com")
        app.buttons["continueButton"].tap()

        XCTAssertEqual(app.staticTexts["statusMessage"].label, "Welcome")
    }

    func testInvalidEmailShowsHelpfulMessage() {
        let app = XCUIApplication()
        app.launch()

        let email = app.textFields["emailField"]
        XCTAssertTrue(email.waitForExistence(timeout: 5))
        email.tap()
        email.typeText("not-an-email")
        app.buttons["continueButton"].tap()

        XCTAssertEqual(
            app.staticTexts["statusMessage"].label,
            "Enter a valid email"
        )
    }
}
```

### Steps to reproduce

1. In Xcode, choose **File → New → Project → iOS → App**. Call the project `RaincheckLogin` (any name is fine), choose SwiftUI, and enable the UI Testing Bundle if the wizard offers the option. Otherwise add it with **File → New → Target → UI Testing Bundle**.
2. Replace the generated app view with the SwiftUI `ContentView` above. Keep the generated `@main` app entry point.
3. Open the generated UI test file, replace its contents with `LoginFlowUITests`, and change `MyApp` in imports only if your project template requires one. The sample does not import the app module because UI tests interact through the launched application.
4. Choose an iPhone Simulator in the Xcode toolbar and run **Product → Test**. Confirm both tests pass, then open the Report navigator to inspect the test run and its failure details.
5. Change the app’s valid-email branch from `"Welcome"` to `"Hello"`, leaving the UI test expectation unchanged. Run the tests again. The app should build, but `testValidEmailShowsWelcome` should fail at the label assertion. This distinguishes “the code compiles” from “the user-visible behavior stayed correct.” Restore `"Welcome"` afterward.
6. For a selector experiment, remove `.accessibilityIdentifier("continueButton")` and change the test query to `app.buttons["Continue"]`. Run it once, then change the button title to `"Next"`. Compare this text-based selector with a stable identifier: the identifier should continue to find the control after copy changes, while a text selector ties the test to that copy. Restore the identifier and title after the comparison.
7. For a CI-style run, find the scheme and an available simulator name in Xcode, then run:

```sh
xcodebuild test \
  -project RaincheckLogin.xcodeproj \
  -scheme RaincheckLogin \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -resultBundlePath TestResults.xcresult
```

Running projects in XCode IDE requires simulators, so make sure that your selected destination is a simulator that you've actually installed on your device. The project it builds includes test results and logs, and coverage when enabled. Xcode supports test repetition too if you want to play with that. Add `-test-iterations 10 -run-tests-until-failure` to a focused `xcodebuild test` command.

### Observations

Run on a Mac with Xcode 27.2 (build 27B52) and the iPhone 18 Pro simulator (iOS 27), both UI tests passed on the unmodified app: 2 tests, 0 failures, ~19s. After changing the valid-email branch from "Welcome" to "Hello" and leaving the test unchanged, the app still built and launched, but `testValidEmailShowsWelcome` failed on the label assertion (`XCTAssertEqual failed: ("Hello") is not equal to ("Welcome")`, LoginFlowUITests.swift:14), while `testInvalidEmailShowsHelpfulMessage` still passed. That is the whole point: compilation succeeded, but the UI test caught the user-visible regression. The screenshots below show the correct "Welcome" state (test passes) and the regressed "Hello" state (test fails); the `.xcresult` bundles from both runs hold the full results.

![App shows "Welcome" after a valid email, so testValidEmailShowsWelcome passes](curiosityReportImages/raincheck-welcome-pass.png)

![App shows "Hello" after the deliberate regression, so testValidEmailShowsWelcome fails](curiosityReportImages/raincheck-hello-regression.png)

I did not run the selector comparison (step 6) in this pass; from the test logic, changing the button's wording should break a title-based query (`app.buttons["Continue"]`) while a query on the unchanged accessibility identifier should keep finding the control, which is a quick follow-up to confirm.
## What I learned

The key surprise was that XCTest is not one kind of test, it's way more expansive than just unit tests. In current Xcode projects it can mean established XCTest unit and performance APIs, or UI automation through XCUITest, while Swift Testing is the newer default direction for many unit tests. That makes the sensible choice a mix: test business rules quickly at the unit level, then use a smaller number of UI tests to verify important user journeys end to end.

The experiment also shows why this connects to CI/CD: a test that catches a visible regression before merge is valuable, but an unstable or overly broad UI suite can slow feedback and be hard to diagnose. A useful pipeline needs a repeatable simulator destination, stable selectors, clear test results, and a deliberate balance between quick checks on every change and broader device/configuration coverage less often. I’ve now run the reproduction on a real Xcode setup and recorded the actual `.xcresult` from both the passing and the regressed runs; next I would like to try the same flow in Maestro to compare the maintenance experience firsthand.

## Sources

- [Apple: XCTest](https://developer.apple.com/documentation/xctest/)
- [Apple: Adding tests to your Xcode project](https://developer.apple.com/documentation/xcode/adding-tests-to-your-xcode-project)
- [Apple: Running tests and interpreting results](https://developer.apple.com/documentation/xcode/running-tests-and-interpreting-results)
- [Apple: Determining how much of your code tests cover](https://developer.apple.com/documentation/xcode/determining-how-much-of-your-code-tests-cover)
- [Apple: Xcode command-line tool reference](https://developer.apple.com/documentation/xcode/xcode-command-line-tool-reference)
- [Apple: Xcode Cloud](https://developer.apple.com/xcode-cloud/)
- [Appium: Official drivers, including XCUITest](https://appium.io/docs/en/latest/ecosystem/drivers/)
- [Maestro: iOS support](https://docs.maestro.dev/get-started/supported-platform/ios)
- [Maestro: Quickstart](https://docs.maestro.dev/get-started/quickstart)
