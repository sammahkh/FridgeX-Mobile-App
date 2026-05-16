# FridgeX Mobile App

The FridgeX Mobile App is a Flutter-based application that interacts with the [FridgeX Backend](https://github.com/janaAburihan/FridgeX-Backend) to provide a smart refrigerator experience. Users can view recognized food, get recipe suggestions, manage the shopping list, and control the fridge remotely.


## Features

Food Recognition – Scan and view food items inside the fridge via camera snapshots from the backend.

Recipe Management – View suggested recipes, save them to My Recipes, mark favorites, and add or edit recipes manually (like a personal cookbook)

Shopping List – Add missing ingredients from recipes to the shopping list or add/delete items manually.

Remote Fridge Control – close, and lock/unlock the fridge door via the backend.

Animated Splash Screen – Engaging animation when the app starts.

Dark Mode Support – Switch between light and dark themes.

Local Storage with SQLite – Stores recipes, fridge items, shopping list, and favorites offline.

Push Notifications – Receive alerts when the fridge door is left open (via Firebase Cloud Messaging).

QR Code Authentication – Secure QR code login for first-time users or if the device is not authenticated yet.


## Technologies

Flutter & Dart – Cross-platform mobile development

SQLite – Local storage for recipes, fridge items, and shopping lists

Firebase Core & FCM – Push notifications and backend integration

Provider – State management

Animated Splash Screen – Engaging startup experience

QR Code Scanner – Secure device authentication

HTTP / REST – Communication with FridgeX Backend


## Screens

QR Screen – QR code login

Splash Screen – Animated intro

Home Screen – Main dashboard

Inside View – Camera view of fridge

Food Recognition – See fridge contents

Recipe Suggestion – Suggested recipes based on available ingredients

My Recipes – Saved recipes

Favorite Recipes – Favorite recipes

Shopping List – Track missing ingredients

Door Control – Remote control: open, close, lock/unlock


## Demo Video
[Watch the FridgeX Demo Video here](https://drive.google.com/drive/u/1/folders/15mVFYLILvFBbURT3xkuJ2Joa9Oo190EC)


