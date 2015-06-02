#Modelos

###User
    -id: Incremental
    -name: String
    -email: string
    -password: string 100
    -dni: string 8
    -born_date: Date
    -reg_date: Date
    -phone: string 16
    -cc_data: int
    -is_admin: boolean

    -HAS-MANY: auction
    -HAS-MANY: comment
    -HAS-MANY: offer

###Auction

    -id: Incremental
    -created_at: timeStamp
    -end_date: integer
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
    -created_at: timestamp
    -response: text
    -responseDate: Date

    -BelongsTo: auction

###Offer

    -id: Incremental
    -amount: double
    -reason: text

    -BelongsTo: user
    -belongsTo: Auction