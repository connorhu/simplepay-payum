# Változásnapló

A csomag a [SemVer](https://semver.org/lang/hu/) szerint verziózódik. A `0.x`
sor azt jelenti, hogy a nyilvános API még mozog: egy `0.y.z` → `0.(y+1).0`
váltás törő változást is tartalmazhat, a javító kiadások (`0.y.z` → `0.y.(z+1)`)
viszont visszafelé kompatibilisek.

## [Nem kiadott]

## [0.1.0] – 2026-12-08

Az első kiadás. Payum gateway az OTP SimplePay v2 fizetéshez, a
[`codeconjure/simplepay`](https://github.com/connorhu/simplepay-lib)
protokoll-kliens fölött, Sylius-függetlenül; a háromrétegű
SimplePay-integráció középső rétege (a Sylius-réteg a
[`codeconjure/simplepay-sylius-plugin`](https://github.com/connorhu/simplepay-sylius-plugin)).
Eddig tag nélküli `dev-main`-en élesben futott a
`praemonstratensis/egyhazzene-bolt` boltban.

### Hozzáadva

- `SimplePayGatewayFactory` (`simplepay`) és az `Api` (a protokoll-kliens, a
  merchant, a környezet és a pénznem a gateway beállításaiból).
- Actionök: `CaptureAction` (`/start` és átirányítás a fizetőoldalra; lezárt
  fizetésre `PaymentAlreadySettledException`), `StatusAction`, `SyncAction`
  (`/query`; ismeretlen tranzakcióra `TransactionNotFoundException`),
  `NotifyAction` és `ResolveIpnAction` (az IPN aláírás-ellenőrzése és az
  aláírt visszaigazolás), `RefundAction`.
- `StatusMap` és `TransitionGuard` — a SimplePay-állapotok leképezése, és hogy
  egy késve érkező, régebbi állapot ne írjon felül egy újabbat.
- `Details` — a fizetés részleteinek kulcsai egy helyen.
- Symfony-bundle (`SimplePayPayumBundle`) a gateway factory builderrel, ami a
  konténerből kapja a PSR-18 klienst, a PSR-17 factorykat és a loggert; a
  szolgáltatás-konfiguráció PHP (Symfony 8-on nincs `XmlFileLoader`).
- Kapuk: PHPUnit, PHPStan, ECS — GitHub Actionsön, PHP 8.4–8.6 és Symfony
  7.4 / 8.2 mátrixon, plusz egy `--prefer-lowest` tesztfutás.

### Változott

- A `codeconjure/simplepay` követelménye `dev-main` helyett `^0.1`; a
  `minimum-stability: dev` és a `vcs` repository kikerült.

[Nem kiadott]: https://github.com/connorhu/simplepay-payum/compare/0.1.0...main
[0.1.0]: https://github.com/connorhu/simplepay-payum/releases/tag/0.1.0
