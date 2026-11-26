# Неделя 10 — CPI и вывод из vault

Сквозной проект курса Solana Builders: **Liquidity Vault** — программа на Anchor, которая принимает токены пользователей в общий «котёл» и выдаёт взамен share-токены (долю).

## В devnet

| | |
|---|---|
| Программа | [`12FLqpW7…`](https://explorer.solana.com/address/12FLqpW7BPwwfLxVk9zUtnK6gHPzNE17K6xBTGwu3jTF?cluster=devnet) |
| Тестовый токен | [`Dc3SwyAQ…`](https://explorer.solana.com/address/Dc3SwyAQ2KDY6s2fLopWwouvEccLS5r9V6ogQxL4MKuB?cluster=devnet) |
| VaultState | [`98aZwi8Y…`](https://explorer.solana.com/address/98aZwi8Y7wZEVaPVrxp56tm9KWZEyb6Y69Us5ktb39Hz?cluster=devnet) |
| Хранилище токенов | [`AxCKqb7u…`](https://explorer.solana.com/address/AxCKqb7u5KxH4YkdGbt5rk5XbyrhiNJY2oaSE3eGvffj?cluster=devnet) |
| Share-токен | [`CoAP8hLS…`](https://explorer.solana.com/address/CoAP8hLS78Zh9wrKt2xEKDEmTq16DEp7WieCzFn1YSpc?cluster=devnet) |
| Карточка пользователя | [`HuCyfSn3…`](https://explorer.solana.com/address/HuCyfSn3rkRXMkg9okEs7GtP9ZyAaEFckdEkKy3m1Qhp?cluster=devnet) |
| Транзакция `initialize_vault` | [tx](https://explorer.solana.com/tx/3nggu6sPV3hiaT613jEqA72Dtw1oAP2bWytjn9TY3ugqaq8gX4XmWAdtDzD23q6kHrNbCyE9prL4yKLQzJDAAZUt?cluster=devnet) |
| Транзакция `create_user_card` | [tx](https://explorer.solana.com/tx/59kiuGuZQLXbscVtxsNgwjoi6RP5TsxV1cei1d3hqtbRU9ai4FqhL9eeQ1XGxRMc5y1d32wbrNgWG5iCnpxD3AJv?cluster=devnet) |
| Транзакция `deposit(100)` | [tx](https://explorer.solana.com/tx/4LAQsUnK88bdJsyN59TjQPm2VBThpc2BtxequjcwexJHQzvtx3TC3u8LwpPQTk24CfNrUjxtWan1CoHWes6vtWsq?cluster=devnet) |
| Транзакция `withdraw(40)` | [tx](https://explorer.solana.com/tx/61MxMmyaorouTGDRxMSJDPZr8igybXgJUSdVgncDxN7Gtu88yV7vMwiJhu1VC36tQzRB3QjeQqRRtvKwQJNmg7a6?cluster=devnet) |

## Что сделано

`withdraw(shares)` — пользователь возвращает share-токены и забирает свою долю: `tokens = shares × total_tokens / total_shares`.

## Какие CPI видны в транзакции вывода

Открой [транзакцию withdraw](https://explorer.solana.com/tx/61MxMmyaorouTGDRxMSJDPZr8igybXgJUSdVgncDxN7Gtu88yV7vMwiJhu1VC36tQzRB3QjeQqRRtvKwQJNmg7a6?cluster=devnet) → блок **Instructions** → внутри инструкции нашей программы два **inner instructions** в Token Program:

| # | Inner instruction | Кто подписывает | Зачем |
|---|---|---|---|
| 1 | `Burn` | пользователь (его подпись пробрасывается в CPI) | сжечь возвращённые shares |
| 2 | `TransferChecked` | **PDA `VaultState`** — `invoke_signed` с seeds `["vault", mint, bump]` | отправить токены из хранилища пользователю |

У PDA нет приватного ключа, поэтому подписать перевод из хранилища может только сама программа (в Anchor — `CpiContext::new_with_signer`). Человек такую транзакцию подделать не может.

В примере: внесено 100, выведено 40 shares → получено 40 токенов, в vault осталось `total_tokens = 60`, `total_shares = 60`.

Ошибки: `ZeroAmount`, `VaultEmpty`, `WithdrawTooSmall`; больше своих shares — падает `burn` в Token Program; без карточки — `AccountNotInitialized`.

## Схема аккаунтов

```
                 ┌──────────────────────────────┐
  admin ───────► │ VaultState  PDA ["vault", mint] │  admin, token_mint, total_tokens, total_shares
                 └──────┬───────────────┬──────────┘
          authority     │               │   mint authority
                        ▼               ▼
   vault_token_account PDA          share_mint PDA
   ["vault_tokens", mint]           ["share_mint", mint]
   (здесь лежат токены)             (квитанции-доли, 6 знаков)

  user ───────► UserCard PDA ["user_card", vault_state, user]   deposited, shares
```

| Аккаунт | Seeds | Владелец / authority | Что хранит |
|---|---|---|---|
| `VaultState` | `["vault", token_mint]` | программа | admin, токен, адреса хранилища и share-токена, `total_tokens`, `total_shares` |
| `vault_token_account` | `["vault_tokens", token_mint]` | PDA `VaultState` | внесённые токены |
| `share_mint` | `["share_mint", token_mint]` | PDA `VaultState` | share-токен (выпускает только программа) |
| `UserCard` | `["user_card", vault_state, user]` | программа | сколько пользователь внёс и сколько у него shares |

Хранилищем и share-токеном распоряжается PDA, у которого нет приватного ключа. Поэтому ни админ, ни кто-то другой не может забрать токены или напечатать shares в обход программы. Адрес карточки вычисляется из адреса пользователя, так что её всегда можно найти без списка всех пользователей.

## Запуск

```bash
npm install
anchor build
npm test                       # 13 тестов на локальном валидаторе
anchor deploy --provider.cluster devnet
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npm run devnet
```

`npm run devnet` создаёт тестовый токен, проходит весь сценарий недели и печатает ссылки на Explorer.

Файлы ключей (`*-keypair.json`, `id.json`) в репозиторий не попадают: они в `.gitignore`.
