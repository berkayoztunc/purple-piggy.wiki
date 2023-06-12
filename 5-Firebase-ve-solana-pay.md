Normalde çoğu örnekte Next.js üzerinde Vercel deploy olarak yapılmış. Ben de farklı bir deploy deneyimi eklemek istedim. Firebase üzerinde Firestore ile daha programatik bir ödeme sistemi yapabilirsiniz ve her şeyi serverless bir şekilde sunabilirsiniz. Firebase'in hosting'i üzerinde dapp'inizi statik bir şekilde yayınlayabilirsiniz. Bu tarz özellikler için Firebase'i tercih ettim; ayrıca kimse bunu daha önce yapmamış.

Firebase Kurulumu
Firebase üzerinden Cloud Functions kısmı ücretsizdir ve oldukça fazla request sayısı sağlamaktadır. Bunun için Firebase projenizin "blaze" planında olması gerekmektedir. Eğer aşım gerçekleşirse kartınızdan para çekilecektir.

Firebase oluşturmak için [buraya](https://console.firebase.google.com/) tıklayın. Sonrasında Gmail hesabınızla giriş yapın. Giriş yaptıktan sonra plan seçim kısmında "blaze" plana geçebilirsiniz. Bu işlemler tamamlandıysa "Functions" kısmına geçebiliriz. Functions'ı aktif ettiğimizde bize bir kurulum yönergesi verilecektir. Oradaki kurulumları tamamladıktan sonra Firebase CLI ve çalışacağınız klasör hazır olacaktır.

Kurulum kodları:
```
npm install -g firebase-tools
mkdir solana-qr
cd solana-qr
firebase login
firebase init functions
```


Kurulum sırasında TypeScript seçmeyi unutmayın ve mutlaka Node.js'in 18. sürümünü kullanın.

Tüm kurulumlar tamamlandı, sıra geldi kod yazmaya.

Functions için kodlar /functions/src/index.ts içerisine yazılacaktır.

Proje dosya dizini:
```
- functions
  - src
    - index.ts // ana işlemler 
    - idl.ts // programın IDL dosyası
```

Kod içerisindeki fonksiyonlar için index.ts üzerinde detaylı açıklamalar bulunmaktadır.

## Önemli Değişkenler
Zamanımın kısıtlı olduğu için index.ts üzerinde çok fazla parametre ve environment değişkeni tanımlayamadım, ancak sistem içinde bir adet önemli alan bulunmaktadır: Program ID kısmı. Bu kısma daha önceki adımlarda Anchor üzerinde ürettiğiniz program ID'sini girmeniz gerekmektedir. İsterseniz response mesajlarını ve sistem logosunu da özelleştirebilirsiniz.



```ts
 const programID = new web3.PublicKey("FZaN7Fs58eKPa6NJ93EeKt1j5x6ZUcCAGsKif7mgeWaZ");
```

## Firebase deploy

Firebase deploy işlemi için öncelikle Firebase CLI kurulumunu yapmanız gerekmektedir. Bu işlem tamamlandıktan sonra sistem size bir URL verecektir; bu URL'yi Firebase üzerinden Functions kısmında öğrenebilirsiniz. Orada trigger alanında URL şeklinde yer almaktadır.

![](https://github.com/berkayoztunc/purple-piggy/blob/master/tutorials/images/fireabase.png)

```
firebase deploy --only functions
```

## Kod detayları

Kodumuz aslında Firebase üzerinde basit bir Express API şeklinde başlamaktadır. Sonrasında Anchor ve Web3.js ile bu API uçlarında etkileşim sağlıyoruz. Solana Pay'de benden 2 uç (GET ve POST) istemektedir.

Bu kısmı biraz uzun yazacağım çünkü asıl önemli olan konu Solana Pay kısmıdır; yoksa bir çoğunuz Express ile API yazabilirsiniz.

Solana Pay işlemi için QR taratıldığında verilen URL'ye bir GET isteği göndermektedir. Zaten bu URL'yi siz QR oluştururken Solana Pay'in createQR kısmına parametre olarak veriyorsunuz.

createQR kullanımı için /dapp/PurplePiggy/src/components/ClaimFromPiggy.tsx dosyasına bakabilirsiniz.

Oluşan QR içerisindeki link taratıldığında cüzdan uygulaması tarafından sizin GET ucunuza otomatik olarak iletilmektedir. Bu kısımda cüzdan bir doğrulama yapmakta, bir nevi options isteği gibidir.

Sonrasında API ucunuz GET isteğine 200 response'u, icon'ları ve label'leri döndürdüğünde, bu sefer cüzdanınız hemen ardından POST request adımına geçmektedir. Cüzdan o sırada loading ekranında beklemektedir.

POST isteği biraz daha farklıdır. AYNI URL'ye bu sefer POST olarak istek atılmakta ve body'de sadece cüzdan numarası gönderilmektedir. Dikkat edin, imzalı değil sadece cüzdan numarası.

Bu işlemden sonra POST kodları içinde:
```ts
const accountField = req.body?.account;
const account = new web3.PublicKey(accountField);
```

şeklinde gelen cüzdanı bir public key'e çeviriyoruz. Bundan sonra geriye sadece Anchor ve Solana Web3.js ile programımıza ait olan fonksiyonu çalıştırmak için gerekli kodları yazmaktır.

Kodlar tamam, fakat burada bir fark olması gerekmektedir. Normalde front-end ve test üzerinde Anchor metodlarının .rpc ile sonlandığını görmüşsünüzdür. 

```ts
// test.ts
await program.methods
      .deposite(amount)
      .accounts({
        vault: pda,
        authority: vaultOwner.publicKey,
        systemProgram: anchor.web3.SystemProgram.programId,
      })
      .signers([vaultOwner])
      .rpc();

// dapp/PurplePiggy/src/components/ClaimFromPiggy.vue
 await program.value.methods
        .deposite(new anchor.BN(depositeAmount.value * LAMPORT_PER_SOL))
        .accounts({
            vault: new anchor.web3.PublicKey(PDA.value),
            authority: wallet.value.publicKey,
            systemProgram: SystemProgram.programId,
        })
        .rpc();

// functions/src/index.ts
const ix = await program.methods
    .deposite(new BN(AMOUNT))
    .accounts({
      vault: new web3.PublicKey(PDA),
      authority: sender,
      systemProgram: web3.SystemProgram.programId,
    })
    .instruction();        
 ```
 Püf noktası :D 

Püf noktası burada!

Buradaki fark, isteği .rpc ile göndermememizdir. Zaten bir imzacı olmadığı için gönderemezsiniz. Çünkü cüzdandan sadece account numarası gelmektedir. Bu yüzden burada instruction kullanmaktayız.

Oluşan instruction bir transaction dizisine eklenir, ardından serileştirilir ve base64'e çevrilir.

Sonrasında response olarak bu base64 işlem metnini ve mesajımızı göndeririz.

 ```ts
 res.status(200).send({ transaction: base64Transaction, message });
 ```

Bu işlem sonrasında cüzdan üzerinde gerekli olan bilgiler görünür hale gelir ve imza talep eder. Eğer imzalanırsa, etkileşim tamamlanmış olur. Bundan sonraki adımları bu örnekte işlemedim, fakat Solana Pay'deki "handle" bölümüne bakarak bu kısmı tamamlayabilirsiniz.


 ## Solana Pay LİNK 

Benim de denemeden anlayamadığım bir konu, Solana Pay için link durumudur. Solana Pay için bazı link şemaları bulunmaktadır:
```ts
const url = encodeURL({ recipient, amount, reference, label, message, memo });

// ve

solana:<recipient>
      ?amount=<amount>
      &spl-token=<spl-token>
      &reference=<reference>
      &label=<label>
      &message=<message>
      &memo=<memo>
```


Bu iki örnek spesifik olarak X kişisinden Y kişisine SPL ve SOL göndermek için kullanılmaktadır. Fakat biz direkt bir programa ait olan bir fonksiyonu çalıştırmak istiyoruz. Bu yüzden bu link şemasını kullanamayız.

Bunun yerine direkt link + query parametreleriyle işlemimizi gerçekleştiririz. Solana Pay, QR oluştururken ve GET isteği gönderirken tüm alanlarda query parametrelerini direk taşımaktadır. Bu yüzden özellikle bir parametre taşımak istiyorsanız, Program metodunuza query parametrelerini iletebilirsiniz.

Ben projede aşağıdaki gibi kullandım. Ana API ucuna &pda ve &amount parametrelerini ekledim. Bu sayede hangi piggy'e ne kadar göndermek istediğime bağlı olarak farklı QR'lar oluşturup telefona parametre olarak gönderebiliyorum. Solana Pay sırasında telefondaki cüzdanınızda bu değerleri değiştirmenize imkan

```ts
// dapp/PurplePiggy/src/components/ClaimFromPiggy.vue
"https://myspacialfunction-qo2dv4mlkq-uc.a.run.app/api/v1/qr-deposite?pda=" +PDA.value +"&amount=" +depositeAmount.value * LAMPORT_PER_SOL,`

```