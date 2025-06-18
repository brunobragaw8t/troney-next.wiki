![Troney database diagram](https://i.imgur.com/D6oNdoq.png)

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


Table buckets {
  id uuid [primary key]
  user_id uuid [not null]
  name varchar [not null]
  budget decimal [not null]
  type varchar [note: 'percentage or absolute']
  created_at timestamp
  updated_at timestamp
}

Ref user_buckets: buckets.user_id > users.id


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


Table expenses {
  id uuid [primary key]
  user_id uuid [not null]
  wallet_id uuid [not null]
  bucket_id uuid [not null]
  category_id uuid [not null]
  title varchar [not null]
  description varchar
  value decimal [not null]
  source varchar
  date date
  created_at timestamp
  updated_at timestamp
}

Ref user_expenses: expenses.user_id > users.id
Ref wallet_expenses: expenses.wallet_id > wallets.id


Table movements {
  id uuid [primary key]
  user_id uuid [not null]
  type varchar [not null, note: 'wallet or bucket']
  wallet_id_source uuid
  wallet_id_target uuid
  bucket_id_source uuid
  bucket_id_target uuid
  value decimal [not null]
  date date
  created_at timestamp
  updated_at timestamp
}

Ref user_movements: movements.user_id > users.id
Ref movements_from_wallet: movements.wallet_id_source > wallets.id
Ref movements_to_wallet: movements.wallet_id_target > wallets.id
Ref movements_from_bucket: movements.bucket_id_source > buckets.id
Ref movements_to_bucket: movements.bucket_id_target > buckets.id
```