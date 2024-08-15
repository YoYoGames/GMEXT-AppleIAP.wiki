<a id="top"></a>

# **Promotions**

This is the Apple IAP Promotions module, which allows you to promote in-app purchases.

> **Apple IAP Object:** https://developer.apple.com/documentation/storekit/skproductstorepromotioncontroller?language=objc

For more information on promoting in-app purchases, see:

> https://developer.apple.com/documentation/storekit/skpaymenttransactionobserver/promoting_in-app_purchases?language=objc

## Functions

These are the module's functions:

* [iap_Promotion_Order_Fetch](promotions#iap_promotion_order_fetch)
* [iap_Promotion_Order_Update](promotions#iap_promotion_order_update)
* [iap_Promotion_Visibility_Fetch](promotions#iap_promotion_visibility_fetch)
* [iap_Promotion_Visibility_Update](promotions#iap_promotion_visibility_update)

## Constants

These are the module's constants:

* [iap_promotion_event_id](promotions#iap_promotion_event_id)
* [iap_promotion_visibility](promotions#iap_promotion_visibility)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# iap_Promotion_Order_Fetch

> **Apple IAP Function:** [fetchStorePromotionOrderWithCompletionHandler](https://developer.apple.com/documentation/storekit/skproductstorepromotioncontroller/2915873-fetchstorepromotionorderwithcomp?language=objc)

This function reads the product order override that determines the promoted product order on this device.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> iap_Promotion_Order_Fetch()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[iap_promotion_event_id](promotions#iap_promotion_event_id)|The constant value `iap_promotion_order_fetch`.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the fetch succeeded or not.|
|products|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON string containing information on the products.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# iap_Promotion_Order_Update

> **Apple IAP Function:** [updateStorePromotionOrder:completionHandler:](https://developer.apple.com/documentation/storekit/skproductstorepromotioncontroller/2915874-updatestorepromotionorder?language=objc)

This function overrides the promoted product order on this device.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> iap_Promotion_Order_Update(products)
> ```

|Argument|Type|Description|
|----|----|----|
|products|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON-encoded string of an array of IAP identifiers.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[iap_promotion_event_id](promotions#iap_promotion_event_id)|The constant value `iap_promotion_order_update`.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the update was successful or not.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# iap_Promotion_Visibility_Fetch

> **Apple IAP Function:** [fetchStorePromotionVisibilityForProduct:completionHandler:](https://developer.apple.com/documentation/storekit/skproductstorepromotioncontroller/2915867-fetchstorepromotionvisibilityfor?language=objc)

This function reads the visibility setting of a promoted product in the App Store for this device.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> iap_Promotion_Visibility_Fetch(product)
> ```

|Argument|Type|Description|
|----|----|----|
|product|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product identifier for which to get the visibility.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[iap_promotion_event_id](promotions#iap_promotion_event_id)|The constant value `iap_promotion_visibility_fetch`.|
|product|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product identifier.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the fetch was successful or not.|
|visibility|[iap_promotion_visibility](promotions#iap_promotion_visibility)|The visibility of the product.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# iap_Promotion_Visibility_Update

> **Apple IAP Function:** [updateStorePromotionVisibility:forProduct:completionHandler:](https://developer.apple.com/documentation/storekit/skproductstorepromotioncontroller/2915868-updatestorepromotionvisibility?language=objc)

This function updates the visibility of the product on the App Store, per device.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> iap_Promotion_Visibility_Update(product, visibility)
> ```

|Argument|Type|Description|
|----|----|----|
|product|[iap_promotion_event_id](promotions#iap_promotion_event_id)|The IAP identifier of the product.|
|visibility|[iap_promotion_visibility](promotions#iap_promotion_visibility)|The visibility of the product.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[iap_promotion_event_id](promotions#iap_promotion_event_id)|The constant value `iap_promotion_visibility_update`.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the fetch was successful or not.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# iap_promotion_event_id

This constant represents an async event ID (or type) related to IAP promotions.

These constants are referenced by the following functions:

* [iap_Promotion_Order_Fetch](promotions#iap_promotion_order_fetch)
* [iap_Promotion_Order_Update](promotions#iap_promotion_order_update)
* [iap_Promotion_Visibility_Fetch](promotions#iap_promotion_visibility_fetch)
* [iap_Promotion_Visibility_Update](promotions#iap_promotion_visibility_update)

<br>

|Member|Description|
|----|----|
|`iap_promotion_purchase`|This event ID indicates a response to a promotion purchase.|
|`iap_promotion_order_fetch`|This event ID indicates a response to an order fetch.|
|`iap_promotion_order_update`|This event ID indicates a response to an order update.|
|`iap_promotion_visibility_fetch`|This event ID indicates a response to a fetch of visibility settings.|
|`iap_promotion_visibility_update`|This event ID indicates a response to an update of visibility settings.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# iap_promotion_visibility

This constant represents the possibilities for promotion visibility.

These constants are referenced by the following functions:

* [iap_Promotion_Visibility_Fetch](promotions#iap_promotion_visibility_fetch)
* [iap_Promotion_Visibility_Update](promotions#iap_promotion_visibility_update)

<br>

|Member|Description|
|----|----|
|`iap_promotion_visibility_default`|Use the default promotion visibility.|
|`iap_promotion_visibility_show`|Show promotions.|
|`iap_promotion_visibility_hide`|Hide promotions.|

<br>