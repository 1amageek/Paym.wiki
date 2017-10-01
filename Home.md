```

/**
 通貨単位
 */
enum Currency {
    case usd
    case eur
    case gbp
    case aud
    case nzd
    case hkd
    case chf
    case cad
    case jpy
}

/**
 購入するItem
 */
class Item {
    enum ItemType {
        case SKU
        case tax
        case shipping
        case discount
    }
    var name: String = "ITEM_NAME"
    var amount: Double = 0
    var quantity: Int? = nil
    var currency: Currency = .usd
}

/**
 注文
 */
class Order {
    var customer: Customer?
    var shipping: Shipping?
    var items: [Item] = []
    var amount: Double = 0
}

/**
 プラン
 */
class Plan {
    enum IntervalType {
        case second
        case minute
        case day
        case week
        case month
        case year
    }
    var name: String = "PLAN_NAME"
    var currency: Currency = .usd
    var amount: Double = 0
    var interval: IntervalType = .month
    var intervalCount: Int = 1
}

/**
 定期購入
 */
class Subscription {
    enum BillingType {
        case auto
        case manual
    }
    enum StatusType {
        case error
        case live
        case end
    }
    var customer: Customer?
    var plan: Plan?
    var payment: Payment?
    var billing: BillingType = .auto
    var stats: StatusType = .live
}

/**
 個人情報を含むユーザー情報
 */
class Customer {
    var name: String = "USER_NAME"
    var shippings: [Shipping] = []
    var paymentMethods: [Payment] = []
    var subscriptions: [Subscription] = []
    var invoices: [Invoice] = []
    var receipts: [Receipt] = []
}

/**
 配送先
 */
class Shipping {
    var name: String?
    var postalCode: String?
    var phoneNumber: String?
    var country: String?
    var state: String?
    var city: String?
    var addressLine1: String?
    var addressLine2: String?
}

/**
 支払い
 */
class Payment {
    enum PaymentMethod {
        case card
        case bank
        case applePay
    }
    var method: PaymentMethod = .card
    var customer: Customer?
    var cardID: String? = "CARD_ID" // Stripe
    var bankAccount: String?
}

/**
 銀行アカウント
 */
class BankAccount {
    enum HolderType {
        case individual
    }
    var accountID: String = "ACCOUNT_ID" // Stripe
    var bankName: String = "BANK_NAME"
    var holderName: String = "HOLDER_NAME"
    var holderType: HolderType = .individual
    var country: String = "US"
    var currency: Currency = .usd
}

/**
 請求書
 */
class Invoice {
    var customer: Customer?
    var amount: Double = 0
    var paid: Bool = false
    var receipt: Receipt?
    var orders: [Order] = []
    var subscriptions: [Subscription] = []
}

/**
 領収書
 */
class Receipt {
    var customer: Customer?
    var amount: Double = 0
    var invoice: Invoice?
}

```