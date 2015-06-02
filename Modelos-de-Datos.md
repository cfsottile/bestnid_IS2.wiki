#Modelos

###User
    -id: Incremental
    -name: String
    -email: string
    -password: string 100
    -dni: string 8
    -bornDate: Date
    -regDate: Date
    -phone: string 16
    -ccData: int

    -HAS-MANY: auction
    -HAS-MANY: comment
    -HAS-MANY: offer

###Auction

    -id: Incremental
    -startDate: timeStamp
    -durationInDays: integer
    -description: text
    -image: string

    -belongsTo(owner): user
    -belongsTo(winner): user
    -belongsTo(category): category
    -HAS-MANY: offer
    -HAS-MANY: comment


###Category

    -id: Incremental
    -name: string 50

    -HAS-MANY: Auction

###Comment

    -id: Incremental
    -content: text
    -Date: timestamp
    -response: text
    -responseDate: Date

    -BelongsTo: auction

###Offer

    -id: Incremental
    -amount: double
    -reason: text

    -BelongsTo: user
    -belongsTo: Auction