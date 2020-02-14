OpenTrade stores information in either PostgreSQL or SqLite3. The tables below are created upon installation:

#### Tables
* `exchange` Details of an exchange
* `security` Details of a security
* `user` Stores login credentials for system security
* `sub_account` name and limits of sub-accounts
* `user_sub_account_map` cross-reference table between users and accounts
* `broker_account` mapping between broker and adapter, plus some broker metadata
* `sub_account_broker_account_map` cross reference between (sub account / exchange) and (broker account)
* `position` keeps track of positions
* `stop_book` ???