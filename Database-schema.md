Database schema created with [DBDiagram](https://dbdiagram.io/).

```
Table users {
  id uuid [primary key]
  name varchar [not null]
  email varchar [not null, unique]
  password_hash varchar [not null]
  activated_at timestamp
  created_at timestamp
  updated_at timestamp
}


Table activation_tokens {
  id uuid [primary key]
  user_id uuid [not null, unique]
  value varchar [not null, unique]
  resent_at timestamp
  created_at timestamp
  expires_at timestamp
}

Ref user_activation_token: activation_tokens.user_id - users.id


Table recovery_tokens {
  id uuid [primary key]
  user_id uuid [not null, unique]
  value varchar [not null, unique]
  created_at timestamp
  expires_at timestamp
}

Ref user_recovery_token: recovery_tokens.user_id - users.id


Table wallets {
  id uuid [primary key]
  user_id uuid [not null]
  name varchar [not null]
  balance decimal [not null]
  created_at timestamp
  updated_at timestamp
}

Ref user_wallets: wallets.user_id > users.id


Table categories {
  id uuid [primary key]
  user_id uuid [not null]
  name varchar [not null]
  color varchar
  icon varchar
  created_at timestamp
  updated_at timestamp
}

Ref user_categories: categories.user_id > users.id


Table earnings {
  id uuid [primary key]
  user_id uuid [not null]
  wallet_id uuid [not null]
  title varchar [not null]
  description varchar
  value decimal [not null]
  source varchar
  date date
  created_at timestamp
  updated_at timestamp
}

Ref user_earnings: earnings.user_id > users.id
Ref wallet_earnings: earnings.wallet_id > wallets.id
```