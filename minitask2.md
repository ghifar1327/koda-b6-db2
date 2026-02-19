```mermaid
erDiagram
    USER ||--|| WALLET : have
    WALLET ||--o{ TRANSACTION : record
    PAYMENT_METHOD ||--o{ TRANSACTION : used

    WALLET ||--o{ TRANSFER : as_sender
    WALLET ||--o{ TRANSFER : as_receiver
    TRANSFER ||--|| TRANSACTION : reference
    TRANSACTION ||--|| TOPUP : detail
    TRANSACTION ||--|| PAYMENT : detail

    USER {
        int id PK
        string name
        string email
        string phone
        string password
        datetime created_at
    }

    WALLET {
        int id PK
        int id_user FK
        decimal balance
        string status
        datetime created_at
    }

    TRANSACTION {
        int id PK
        int id_wallet FK
        int id_payment_method FK
        string type_transaction
        decimal amount
        string status
        string reference_number
        datetime created_at
    }

    TRANSFER {
        int id PK
        int sender_wallet_id FK
        int receiver_wallet_id FK
        int id_transaction FK
        decimal amount
        datetime created_at
    }

    TOPUP {
        int id PK
        int id_transaction FK
        string topup_channel
        datetime created_at
    }

    PAYMENT {
        int id PK
        int id_transaction FK
        int id_merchant FK
        decimal amount
        datetime created_at
    }

    PAYMENT_METHOD {
        int id PK
        string method_name
        string provider
        datetime created_at
    }
```


# Entitas dan Penjelasan

## 1. User

Menyimpan data pengguna aplikasi.

### Atribut:
- id (PK)
- name
- email
- phone
- password
- created_at

### Relasi:
- Satu user memiliki satu wallet (1:1).

---

## 2. Wallet

Menyimpan saldo milik user.

### Atribut:
- id (PK)
- id_user (FK)
- balance
- status
- created_at

### Relasi:
- Satu wallet dimiliki satu user.
- Satu wallet memiliki banyak transaksi (1:N).
- Satu wallet dapat menjadi pengirim dan penerima dalam transfer.

---

## 3. Transaction

Mencatat seluruh aktivitas keuangan.

### Atribut:
- id (PK)
- id_wallet (FK)
- id_payment_method (FK)
- type` (Topup / Transfer / Payment)
- amount
- status (Pending / Success / Failed)
- reference_number
- created_at

### Relasi:
- Satu transaksi milik satu wallet.
- Satu transaksi dapat menggunakan satu payment method.
- Satu transaksi dapat menjadi referensi satu transfer.

---

## 4. Transfer

Menyimpan data transfer saldo antar wallet.

### Atribut:
- id (PK)
- sender_wallet_id (FK)
- receiver_wallet_id (FK)
- id_transaction (FK)
- amount
- created_at

### Relasi:
- Satu wallet bisa mengirim banyak transfer.
- Satu wallet bisa menerima banyak transfer.
- Satu transfer memiliki satu referensi transaksi.

---

## 5. TOPUP

Entitas TOPUP digunakan untuk menyimpan detail transaksi pengisian saldo (isi ulang) pada wallet user.

### Atribut:
- id (PK)
- id_transaction
- topup_channel 
- created_at

### Relasi:
- Satu TOPUP memiliki satu TRANSACTION (1:1).
- Satu TRANSACTION bertipe "TOPUP" memiliki satu detail TOPUP.
- TOPUP tidak bisa berdiri sendiri tanpa TRANSACTION.

---

## 6. PAYMENT

### Atribut:
- id (PK)
- id_transaction (FK)
- id_merchant (FK)
- amount
- created_at

### Relasi:
- Satu PAYMENT memiliki satu TRANSACTION (1:1).
- Satu TRANSACTION bertipe "PAYMENT" memiliki satu detail PAYMENT.
- Satu MERCHANT dapat menerima banyak PAYMENT (1:N).

---


## 7. Payment Method

Menyimpan metode pembayaran untuk top up atau transaksi eksternal.

### Atribut:
- id (PK)
- method_name
- provider
- created_at

### Relasi:
- Satu payment method dapat digunakan oleh banyak transaksi (1:N).
