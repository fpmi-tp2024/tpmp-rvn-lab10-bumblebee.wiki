# Specification

## `🚚 Delivery Dynamics. Empowering Your Deliveries.`

> Welcome to the heart of our operations where precision meets efficiency. Our Specification page outlines the core mechanics that drive our delivery success.    
> - **Innovative Routing**: Harnessing advanced algorithms to ensure timely deliveries.    
> - **Packaging Perfection**: Tailoring solutions for secure and pristine package conditions.    
> - **Fleet Features**: Showcasing our state-of-the-art vehicles designed for reliability.      
> - **Customer Connect**: Prioritizing seamless communication for an unparalleled service experience.
       
> _Let’s deliver excellence together._

***

## `Project Objects`

> ### User Object

> Variables:
> - **login**, represents user's login;
> - **password**, represents user's password;
> - **status**, represents user's status.

> Functions:
> - **register()** - function for registering user in the system, returns bool-status of success;
> - **authorization()** - function for checking the status of user in the system, returns status.

> Enumeration (Status):
> - **GUEST: 0** - guest of the system, observing rights;
> - **CUSTOMER: 1** - user-customer of the system, observing & shopping rights;
> - **MANUFACTURER: 2** - user-manufacturer of the system, observing & offering rights.

> ### Class diagram

```mermaid

classDiagram

class AppDelegate {
    +persistentContainer: NSPersistentContainer
    +application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) Bool
    +application(_ application: UIApplication, configurationForConnecting connectingSceneSession: UISceneSession, options: UIScene.ConnectionOptions) UISceneConfiguration
    +application(_ application: UIApplication, didDiscardSceneSessions sceneSessions: Set<UISceneSession>)
    +saveContext()
}

class SceneDelegate {
    +window: UIWindow?
    +scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions)
    +sceneDidDisconnect(_ scene: UIScene)
    +sceneDidBecomeActive(_ scene: UIScene)
    +sceneWillResignActive(_ scene: UIScene)
    +sceneWillEnterForeground(_ scene: UIScene)
    +sceneDidEnterBackground(_ scene: UIScene)
}

class ViewController {
    +viewDidLoad() 
}

class LoginViewController {
    +UsernameLogTF: UITextField!
    +PasswordlogTF: UITextField!
    +IDLogTF: UITextField!
    +viewDidLoad()
    +LoginTap(_ sender: Any)
    +SignUpTap(_ sender: Any)
}

class SignUpViewController {
    +incEmail: UILabel!
    +incPassword: UILabel!
    +mismatchPasswords: UILabel!
    +statusSwitch: UISegmentedControl!
    +createButton: UIButton!
    +usernameTF: UITextField!
    +emailTF: UITextField!
    +passwordTF: UITextField!
    +secondPasswordTF: UITextField!
    +date: UIDatePicker!
    +viewDidLoad()
    +emailEntering(_ sender: Any)
    +passwordEntering(_ sender: Any)
    +secondPasswordEntering(_ sender: Any)
    +termsTap(_ sender: Any)
    +createTap(_ sender: Any)
    +resetForm() 
}

class PolicyViewController {
    +viewDidLoad()
    +xMarkTap(_ sender: Any) 
}

class ProfileViewController {
    +viewDidLoad()
}

class CustomerViewController {
    +viewDidLoad()
}

class VendorViewController {
    +viewDidLoad()
}

class AddProductViewController {
    +addNameTF: UITextField!
    +addCharTF: UITextField!
    +addPriceTF: UITextField!
    +productImageView: UIImageView!
    +addAmountTF: UITextField!
    +viewDidLoad()
    +addImageTap(_ sender: Any)
    +imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any])
    +imagePickerControllerDidCancel(_ picker: UIImagePickerController) 
    +showImage(selectedSource: UIImagePickerController.SourceType)
    +addProductToGalleryTap(_ sender: Any)
    +addProduct(name: String?, characteristics: String?, price: String?, image: String?, amount: Int?)
}

AppDelegate .. SceneDelegate
ViewController .. LoginViewController
LoginViewController .. SignUpViewController
LoginViewController .. ProfileViewController
SignUpViewController .. PolicyViewController
ProfileViewController .. CustomerViewController
ProfileViewController .. VendorViewController
VendorViewController .. AddProductViewController


```

***

## `Project Components`

> ### Component diagram

```mermaid

classDiagram

    namespace Application {

        class System {
            <<component>>
        }

        class User {
            <<component>>
        }

        class Database {
            <<component>>
        }

    }

    User "*" --> System 
    Database "1" --> System

```

> ### File diagram

```mermaid

flowchart LR

subgraph SDK
    File_01[[UIKit]]
    File_02[[Foundation]]
    File_03[[Core Data]]
    File_04[[Core Location]]
end
 
subgraph Project
    direction LR

    File_1[AppDelegate.swift]
    File_2[SceneDelegate.swift]
    File_4[ViewController.swift]
    File_5[PolicyViewController.swift]
    File_6[LoginViewController.swift]
    File_7[SignUpViewController.swift]
    File_8[AddingUserInfo.swift]
    File_9[AddProductViewController.swift] 
    File_12[ProfileViewController.swift]
    File_10[CustomerController.swift]
    File_11[VendorController.swift]   
    File_3[Info.plist] 

    subgraph Base.lproj
        File_101[Main.storyboard]
        File_102[LaunchScreen.storyboard]
    end

    subgraph Assets.xassets
        direction LR   

        File_200[Contents.json]
        File_201[AccentColor.colorset/Contents.json]
        File_202[AppIcon.appiconset/Contents.json]
        File_203[logo.imageset/Contents.json]
        File_204[logo.imageset/Amazon_logo.svg] 
        File_205[add.imageset/Contents.json]
        File_206[add.imageset/addImage.svg] 
        File_207[icon.imageset/Contents.json] 
        File_208[icon.imageset/icon.svg] 
  
        File_200 ~~~ File_201 & File_202 & File_203 & File_204 & File_205 & File_206 & File_207 & File_208
    end 

    File_1 & File_2 -.-> File_4
    File_4 -.-> File_6
    File_6 -.-> File_7 & File_12
    File_7 -.-> File_8 & File_5
    File_12 -.-> File_11 & File_10
    File_11 -.-> File_9
end

File_01[[UIKit]] & File_02[[Foundation]] --> File_1[AppDelegate.swift] 
File_01[[UIKit]] --> File_2[SceneDelegate.swift]
File_01[[UIKit]] & File_03[[Core Data]] --> File_4[ViewController.swift]
File_01[[UIKit]] --> File_5[PolicyViewController.swift]
File_01[[UIKit]] --> File_6[LoginViewController.swift]
File_01[[UIKit]] --> File_7[SignUpViewController.swift]
File_01[[UIKit]] & File_02[[Foundation]] & File_03[[Core Data]] & File_04[[Core Location]] --> File_8[AddingUserInfo.swift]
File_01[[UIKit]] --> File_9[AddProductViewController.swift] 
File_01[[UIKit]] --> File_11[VendorController.swift]   
File_01[[UIKit]] --> File_10[CustomerController.swift]
File_01[[UIKit]] --> File_12[ProfileViewController.swift]


```

***

## `Project Database`

> ### Database diagram

```mermaid

classDiagram

       class CUSTOMER {
           + id : PRIMARY INTEGER
           + login : TEXT
           + password : TEXT
           + address : TEXT
       }
       
       class MANUFACTURER {
           + id : PRIMARY INTEGER
           + login : TEXT
           + password : TEXT
           + name : TEXT
           + description : TEXT
           + address : TEXT
       }

       class PRODUCT {
           + id : PRIMARY INTEGER
           + name : TEXT
           + description : TEXT
           + price : REAL
           + manufacturer: INTEGER
       }

       class RELATIONS {
           + id : PRIMARY INTEGER
           + code : TEXT
           + customer : INTEGER
       }

       class RECEIPT {
           + id : PRIMARY INTEGER
           + code: TEXT
           + product: TEXT
           + quantity: INTEGER
       }
       
       class CONFIG {
           + id : PRIMARY INTEGER
           + type : TEXT
           + description : TEXT
       }

   MANUFACTURER <|-- PRODUCT
   PRODUCT <|-- RECEIPT
   CUSTOMER --|> RELATIONS
   RECEIPT <|-- RELATIONS
   CUSTOMER --|> PRODUCT

```

***

## `Project Build`

> ### Environment Setup:
> - Ensure you have the latest version of XCode and Cocoa Touch installed.
> - Clone the repository using `git clone https://github.com/fpmi-tp2024/tpmp-rvn-lab10-bumblebee.git`.  
> - Navigate to the project directory with `cd ./tpmp-rvn-lab10-bumblebee`.     
       
> ### Building the Project:     
> 
>           cd ./Amazon
>           scheme_list=$(xcodebuild -list -json | tr -d "\n")
>           default=$(echo $scheme_list | ruby -e "require 'json'; puts JSON.parse(STDIN.gets)['project']['targets'][0]")
>           echo $default | cat >default
>           echo Using default scheme: $default
>           # xcrun xctrace returns via stderr, not the expected stdout (see https://developer.apple.com/forums/thread/663959)
>           device=`xcrun xctrace list devices 2>&1 | grep -oE 'iPhone.*?[^\(]+' | head -1 | awk '{=;print}' | sed -e "s/ Simulator$//"`
>           if [ $scheme = default ]; then scheme=$(cat default); fi
>           if [ "`ls -A | grep -i \\.xcworkspace\$`" ]; then filetype_parameter="workspace" && file_to_build="`ls -A | grep -i \\.xcworkspace\$`"; else filetype_parameter="project" && file_to_build="`ls -A | grep -i \\.xcodeproj\$`"; fi
>           file_to_build=`echo $file_to_build | awk '{=;print}'`
>           xcodebuild build-for-testing -scheme "$scheme" -"$filetype_parameter" "$file_to_build" -destination "platform=$platform,name=$device"
> 

***

## `Project License`

> The MIT License (MIT)            
> 
> Copyright © 2024 victoriaSamsonovaaa, tayadj (Github account holders)      
>       
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:     
>        
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.         
>     
> THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.