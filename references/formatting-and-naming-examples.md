# Formatting & Naming Examples

## 1. Variable Naming

```genexus
// GOOD: camelCase for regular variables
&customerName
&totalAmount
&isApproved

// GOOD: Base-attribute casing preserved when the Attribute is not camelCase
// Suppose KB attributes are PROid, CLIcod, EMP_Nom
&PROid
&CLIcod
&EMP_Nom

// BAD: PascalCase or snake_case for regular variables
&CustomerName
&total_amount
&Is_Approved
```

## 2. Subroutines vs. Named Events

```genexus
// GOOD: Sub uses camelCase + EndSub closing comment
Sub 'loadUserPermissions'
    // ...
EndSub // loadUserPermissions

// GOOD: Named Event uses PascalCase + EndEvent closing comment
Event 'ExportReport'
    // ...
EndEvent // ExportReport

// GOOD: System and Control events keep standard casing + EndEvent closing comment
Event Start
    // ...
EndEvent // Start

Event &btnSave.Click
    // ...
EndEvent // &btnSave.Click

// BAD: Inconsistent casing and missing closing comments
Sub 'Load_User_Permissions'
    // ...
EndSub

Event 'exportReport'
    // ...
EndEvent
```

## 3. Multi-line `Parm()` Declarations and Calls (Many Parameters)

When a signature has many parameters (e.g., 5+ parameters), place one parameter per line so callers can easily verify positional correspondence against `Parm()`:

```genexus
// GOOD: Rules of CalculateOrderPricing
Parm(
    in:&CLIcod,
    in:&orderDate,
    in:&couponCode,
    in:&currencyCode,
    out:&discountAmount,
    out:&finalTotal,
    out:&messages
);

// GOOD: Call site (aligned multi-line parameters)
&finalTotal = CalculateOrderPricing.Udp(&CLIcod,
                                        &orderDate,
                                        &couponCode,
                                        &currencyCode,
                                        &discountAmount,
                                        &messages)

// Also acceptable for long procedure names (indented one per line):
CalculateOrderPricing.Call(
    &CLIcod,
    &orderDate,
    &couponCode,
    &currencyCode,
    &discountAmount,
    &finalTotal,
    &messages
)

// BAD: Single-line wall of parameters or missing direction qualifiers
Parm(&CLIcod, &orderDate, &couponCode, &currencyCode, &discountAmount, &finalTotal, &messages);
&finalTotal = CalculateOrderPricing.Udp(&CLIcod, &orderDate, &couponCode, &currencyCode, &discountAmount, &messages)
```

## 4. Refactoring Example: Monolithic Event to SRP + Guard Clauses

### Before (Hard to Debug & Fragile)

```genexus
Event &btnApprove.Click
    If &orderId > 0
        For Each Order
            Where OrderId = &orderId
            If OrderStatus = "P"
                &total = 0
                For Each Order.Item
                    &total += OrderItemQty * OrderItemPrice
                EndFor
                If &total > 1000
                    OrderDiscount = &total * 0.10
                Else
                    OrderDiscount = 0
                EndIf
                OrderStatus = "A"
                Msg("DEBUG total: " + &total.ToString())
            Else
                Msg("Order cannot be approved")
            EndIf
        EndFor
        Commit
    EndIf
EndEvent
```

### After (Clean, Isolated, Maintainable)

```genexus
// Web Panel Event: thin UI orchestration
Event &btnApprove.Click
    If &orderId.IsEmpty()
        Msg("Select an order before approving.")
        Return
    EndIf

    ApproveOrder.Call(
        &orderId,
        &isApproved,
        &messages
    )

    Do 'displayMessages'

    If &isApproved
        Refresh
    EndIf
EndEvent // &btnApprove.Click

Sub 'displayMessages'
    For &message in &messages
        Msg(&message.Description)
    EndFor
EndSub // displayMessages
```

```genexus
// Procedure: ApproveOrder
// Rules:
Parm(
    in:&orderId,
    out:&isApproved,
    out:&messages
);

// Source:
&isApproved = False

For Each Order
    Where OrderId = &orderId

    If OrderStatus <> OrderStatusDomain.Pending
        &messages.Add(CreateMessage("Order is not pending approval."))
        Return
    EndIf

    &orderTotal = CalculateOrderTotal.Udp(&orderId)
    OrderDiscount = CalculateOrderDiscount.Udp(&orderTotal)
    OrderStatus = OrderStatusDomain.Approved
    &isApproved = True
When None
    &messages.Add(CreateMessage("Order not found."))
    Return
EndFor

Commit
```
