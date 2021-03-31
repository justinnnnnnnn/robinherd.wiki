```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Homestar",
        email: "runner@littlejohn.lol"
      },
      2: {
        id: 2,
        username: "Strongbad",
        email: "sbemail@littlejohn.lol"
      }
    },
    account: {
      1: {
        id: 1,
        shares: 500,
        cash: 20000
      },
      2: {
        id: 2,
        stonk_id: 1,
        shares: 400,
        cash: 10000
      }
    },
    stocks: {
      1: {
        id: 1,
        ticker: "GME",
        price: 194.46
      },
      2: {
        id: 2,
        ticker: "HECLA",
        last_price: 5.47,
        percent_change: -3.70  
      },
    ui: {
        loading: true/false,
        modal: true/false
        },
    },
    errors: {
        login: ["Invalid credentials — wrong username or password"],
        signup: ["Username is taken", "Password isn't l33t enough"],
        trade: ["You have not enough minerals"],
    },
    session: { currentUserId: 1 }
}