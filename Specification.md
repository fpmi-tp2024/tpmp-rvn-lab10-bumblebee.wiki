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

> ### AppDelegate Object
>
> Variables:
> - **persistentContainer**, represents the persistent container for the application.
>
> Functions:
> - **application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?)** - function for handling the launch of the application, returns a boolean indicating success;
> - **application(_ application: UIApplication, configurationForConnecting connectingSceneSession: UISceneSession, options: UIScene.ConnectionOptions)** - function for handling the configuration of a new scene session;
> - **application(_ application: UIApplication, didDiscardSceneSessions sceneSessions: Set<UISceneSession>)** - function for handling the discarding of a scene session;
> - **saveContext()** - function for saving the context of the application.

> ### SceneDelegate Object
>
> Variables:
> - **window** - represents the window of the application;
>
> Functions:
> - **scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions)** - function for handling the connection of a new scene;
> - **sceneDidDisconnect(_ scene: UIScene)** - function for handling the disconnection of a scene;
> - **sceneDidBecomeActive(_ scene: UIScene)** - function for handling the activation of a scene;
> - **sceneWillResignActive(_ scene: UIScene)** - function for handling the resignation of a scene;
> - **sceneWillEnterForeground(_ scene: UIScene)** - function for handling a scene entering the foreground;
> - **sceneDidEnterBackground(_ scene: UIScene)** - function for handling a scene entering the background.

> ### ViewController Object
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view.

> ### LoginViewController Object
>
> Variables:
> - **UsernameLogTF** - represents the text field for the username during login;
> - **PasswordlogTF** - represents the text field for the password during login;
> - **IDLogTF** - represents the text field for the ID during login.
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view;
> - **LoginTap(_ sender: Any)** - function for handling the login tap event;
> - **SignUpTap(_ sender: Any)** - function for handling the sign up tap event.

> ### SignUpViewController Object
>
> Variables:
> - **incEmail** - represents the incorrect email label;
> - **incPassword** - represents the incorrect password label;
> - **mismatchPasswords** - represents the mismatch passwords label;
> - **statusSwitch** - represents the status switch control;
> - **createButton** - represents the create button control;
> - **usernameTF** - represents the text field for the username during sign up;
> - **emailTF** - represents the text field for the email during sign up;
> - **passwordTF** - represents the text field for the password during sign up;
> - **secondPasswordTF** - represents the text field for the second password during sign up;
> - **date** - represents the date picker control;
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view.
> - **emailEntering(_ sender: Any)** - function for handling the email entering event.
> - **passwordEntering(_ sender: Any)** - function for handling the password entering event.
> - **secondPasswordEntering(_ sender: Any)** - function for handling the second password entering event.
> - **termsTap(_ sender: Any)** - function for handling the terms tap event.
> - **createTap(_ sender: Any)** - function for handling the create tap event.
> - **resetForm()** - function for resetting the form.

> ### PolicyViewController Object
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view;
> - **xMarkTap(_ sender: Any)** - function for handling the tap event on the x mark.

> ### ProfileViewController Object
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view.

> ### CustomerViewController Object
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view.

> ### VendorViewController Object
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view.

> ### AddProductViewController Object
>
> Variables:
> - **addNameTF** - represents the text field for adding the name of the product.
> - **addCharTF** - represents the text field for adding the characteristics of the product.
> - **addPriceTF** - represents the text field for adding the price of the product.
> - **productImageView** - represents the image view for the product.
> - **addAmountTF** - represents the text field for adding the amount of the product.
>
> Functions:
> - **viewDidLoad()** - function for handling the loading of the view.
> - **addImageTap(_ sender: Any)** - function for handling the tap event on the add image button.
> - **imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any])** - function for handling the selection of an image from the image picker.
> - **imagePickerControllerDidCancel(_ picker: UIImagePickerController)** - function for handling the cancellation of the image picker.
> - **showImage(selectedSource: UIImagePickerController.SourceType)** - function for showing the selected image.
> - **addProductToGalleryTap(_ sender: Any)** - function for handling the tap event on the add product to gallery button.
> - **addProduct(name: String?, characteristics: String?, price: String?, image: String?, amount: Int?)** - function for adding a product with the given parameters.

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
    +avatarProfile: UIImageView!
    +usernameProfile: UILabel!
    +emailProfile: UILabel!
    +idProfile: UILabel!
    +statusProfile: UILabel!
    +birthdayProfile: UILabel!
    +adressProfile: UILabel!
    +editUsernameTF: UITextField!
    +editEmailTF: UITextField!
    +editAddressTF: UITextField!
    +editPasswordTF: UITextField!
    +leaveButton: UIButton!
    +deleteButton: UIButton!
    +editPhotoButton: UIButton!
    +cantLabel: UILabel!
    +cant2Label: UILabel!
    +newBirthday: UIDatePicker!
    +passwordLabel: UILabel!
    +editProfileButton: UIButton!
    +saveTest: UIButton!
    +viewDidLoad()
    +editTapped(_ sender: Any)
    +needToTapSave() 
    +needToTapEdit()
    +rewriteValues(id: Int16, newUsername: String?, newUsernameLabel: UILabel, newEmail: String?, newEmailLabel: UILabel, newBirthday: Date?, newBirthdayLabel: UILabel, newAddress: String?, newAddressLabel: UILabel, newPassword: String?) 
    +editPhotoTap(_ sender: Any)
    +leaveTap(_ sender: Any)
    +deleteTap(_ sender: Any)
    +fetchUser(withId id: Int16, in context: NSManagedObjectContext) User?
    +saveTestTapped(_ sender: Any)
}

class ThankYouViewController {
    +descrLabel: UILabel!
    +viewDidLoad()
    +onMainTap(_ sender: Any)
}

class CustomerViewController {
    +viewDidLoad()
}

class VendorViewController {
    +viewDidLoad()
}

class AddProductViewController {
    +scroll: UIScrollView!
    +myView: UIView!
    +addNameTF: UITextField!
    +addCharTF: UITextField!
    +addPriceTF: UITextField!
    +productImageView: UIImageView!
    +addAmountTF: UITextField!
    +viewDidLoad()
    +viewDidLayoutSubviews()
    +addImageTap(_ sender: Any)
    +imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any])
    +imagePickerControllerDidCancel(_ picker: UIImagePickerController) 
    +showImage(selectedSource: UIImagePickerController.SourceType)
    +addProductToGalleryTap(_ sender: Any)
    +addProduct(name: String?, characteristics: String?, price: String?, image: String?, amount: Int?)
}

class CartCollectionView {
    +indexPath: IndexPath?
    +product: exactProd?
    +productsCollection: UICollectionView?
    +nameLabel: UILabel!
    +priceLabel: UILabel!
    +imageView: UIImageView!
    +deleteButtonTap(_ sender: Any)
    +deleteItemFromCollectionView(at indexPath: IndexPath, in collectionView: UICollectionView)
} 

class CartViewController {
    +cartView: UICollectionView!
    +costLabel: UILabel!
    +viewDidLoad()
    +orderButtonTap(_ sender: Any)
    +collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) Int
    +collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) CGSize
    +collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) UICollectionViewCell
}

class GalleryViewController {
    +InfoList: NSDIctionary
    +productsCollection: UICollectionView!
    +viewDidLoad()
    +prepare(for segue: UIStoryboardSegue, sender: Any?) 
    +collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) Int
    +collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) UICollectionViewCell
    +collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) CGSize
    +collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath)
}

class LocationManager {
    +locationManager: CLLocationManager
    +exposedLocation: CLLocation?
    +init()
    +prepare(for segue: UIStoryboardSegue, sender: Any?) 
    +locationManager(_ manager: CLLocationManager, didChangeAuthorization status: CLAuthorizationStatus)
    +getPlace(for location: CLLocation, completion: @escaping (CLPlacemark?) -> Void)
    +getLocation(forPlaceCalled name: String, completion: @escaping(CLLocation?) -> Void)
}

class MapViewController {
    +locationManager = LocationManager()
    +editableLabel: UILabel!
    +mapView: MKMapView!
    +viewDidLoad()
    +mapView(_ mapView: MKMapView, didSelect view: MKAnnotationView)
    +markLocation(title: String, location: CLLocation)
}

class ProductGalleryCollectionViewCell {
    +productImage: UIImageView!
    +nameLabel: UILabel!
    +priceLabel: UILabel!
    +addButton: UIButton!
    +addToCartTap(_ sender: Any) 
}

class ProductViewController {
    +exactProductImage: UIImageView!
    +exactProductName: UILabel!
    +exactProductDescription: UILabel!
    +exactProductPrice: UILabel!
    +addButton: UIButton!
    +amountLabel: UILabel!
    +stepper: UIStepper!
    +selectedProduct: NSDictionary?
    +viewDidLoad()
    +stepperValueChanged(_ sender: Any)
    +addToCartTap(_ sender: Any)
}

AppDelegate .. SceneDelegate
AppDelegate .. ViewController
SceneDelegate .. ViewController
ViewController .. LoginViewController
LoginViewController .. SignUpViewController
LoginViewController .. ProfileViewController
SignUpViewController .. PolicyViewController
ProfileViewController .. CustomerViewController
ProfileViewController .. VendorViewController
CustomerViewController .. CartViewController
CustomerViewController .. MapViewController
CartViewController ..ThankYouViewController
CartViewController .. CartCollectionView
VendorViewController .. MapViewController
MapViewController .. Location Manager
VendorViewController .. AddProductViewController
VendorViewController .. ProductViewController
ProductViewController .. GalleryViewController
GalleryViewController .. ProductGalleryCollectionViewCell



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

       class USER {
           + @nonobjc public class func fetchRequest() -> NSFetchRequest<User>
           + birthday: Date?
           + email: String?
           + id: Int16
           + password: String?
           + status: Int16
           + username: String?
           + adress: String?
       }

       class PRODUCT {
           + @nonobjc public class func fetchRequest() -> NSFetchRequest<ProductItem
           + id: UUID?
           + image: String?
           + name: String?
           + price: String?
           + prodDescription: String?
           + amount: Int16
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
 
   note for USER "Differs into MANUFACTURER and CUSTOMER"
   USER <|-- PRODUCT
   PRODUCT <|-- RECEIPT
   USER --|> RELATIONS
   RECEIPT <|-- RELATIONS
   USER --|> PRODUCT

   CONFIG -- USER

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