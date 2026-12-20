# CS360 Mobile-Architect & Programming
CS360 Coursework at SNHU
**Project Three — Warehouse Inventory**

[[Download the completed Android Studio project ZIP](https://github.com/Nathan-Burlison/CS360-Mobile-Architect-Programming/blob/main/Mod%207/Nathan_Burlison_Inventory_App.zip)]

**Requirements and goals**

I built Warehouse Inventory for staff who need to find stock quickly, keep counts accurate, and spot items that need restocking. The Android app lets users create a local account, sign in, and add, view, update, or delete items. It saves the inventory in SQLite so the records are available the next time the app opens. The app can also send an optional text alert when an item goes from a positive count to zero.

**User interface**

I used my Project Two layouts as the starting point for the sign-in and registration screen, the inventory grid, the item form, the item details screen, and SMS settings. I put search and quantity controls on the grid so staff can find an item by name or SKU and update its count without opening another screen. I used a clear “Out of stock” label so users can recognize a shortage at a glance, and I added a confirmation step before deleting an item.

**Development approach**

I built and checked one workflow at a time. I started with account creation and sign-in, connected the inventory screens to SQLite, and added SMS alerts after the inventory updates worked. I kept database operations separate from the screen code and reused the same item form for adding and editing. In future projects, I can use that approach to isolate bugs and build new features on top of workflows I’ve already verified.

**Testing**

I rebuilt the project from the ZIP, ran Android lint, and ran six automated tests with Robolectric. The tests checked sign-in, inventory changes, data persistence, grid filtering, and both SMS permission choices. They confirmed that the inventory still updates when permission is denied and that an opted-in account can trigger the simulated SMS send. These checks mattered because the same stock update must succeed in either permission state. The Android emulator failed to boot in my test environment, so carrier delivery still needs a device test.

**A challenge I solved**

One challenge was deciding when to send an alert. A count of zero can mean an item was just added, that someone reopened the app, or that stock actually ran out. I compared the previous count with the newly saved count and triggered the alert only when it changed from above zero to zero. That kept the stock status visible while avoiding repeated messages every time the grid refreshed.
Where I was most successful
I’m most proud of the inventory grid. Connecting it to SQLite turned my Project Two layout into a working tool. The grid brings together search, quick quantity changes, and stock status, which are the things staff need most when counting items.
