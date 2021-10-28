# Content Version History
| Time | Ver | Author | Changes |
|-------------|------------|------------|------------------------------------|
| 06/10/2021 | 0.0 | Rony | Initial Docs |
| 06/10/2021 | 0.1 | Rony | Adding Cloud Save Implementation |
| 28/10/2021 | 0.2 | Rony | Change activity diagram                        |
# Introduction
Incremental Game, juga dikenal sebagai clicker games, clicking(on PCs) or tap games(in mobile), adalah video game yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. "Grinding" ini menghasilkan in-game currency yang dimana pemain dapat gunakan untuk meningkatkan rate pendapatan. Di beberapa game, bahkan aktivitas mengklik ini tidak menjadi hal penting, karena game tersebut dimainkan sendiri, termasuk saat pemain tidak ada atau tidak sedang membuka game tersebut, biasa disebut idle game.
# Technical Overview
<ol>
<li> <h2> Target System Requirements </h2>
<b>Platform/OS</b>: Android 4.1 API Level 16 <br/>
</li>
<li> <h2> Tool Used </h2> 

| Users | Tool         | Use                       |
|-------|--------------|---------------------------|
| Prog  | Unity        | Ver 2018.3.3f1            |
| Prog  | Firebase SDK (analytics & storage) | v8.3.0                    |
| Prog  | Android SDK  | Platform API Level 30     |

</li>
<li> <h2>Engines & Middleware</h2> Game ini akan dibuat dengan menggunakan Unity2D game engine. Input system yang digunakan pun masih menggunakan Unity old input system.</li>
<li> <h2>File Format</h2>

| Item        | Value      | Desc                               |
|-------------|------------|------------------------------------|
| Assets      | .png, .ttf | Image and custom font used in game |
| Code Script | .cs        | Game Script                        |

</li>
<li> <h2>Technical Codes</h2>

| Item                 | Value          |
|----------------------|----------------|
| Platform             | Android Mobile |
| Programming Language | C#             |

</li>
</ol>

# Technical Feature
<ol>
<li><h2>Auto Increment</h2>
Pada game ini, pemain bisa mendapatkan koin tanpa harus mengklik/tap screen.
<ol>
<li>Implementasi 1 - Update method <br/>
membuat method CollectPerSecond yang dipanggil pada method Update dengan melakukan pengecekan kalau timer collect lebih dari satu detik.
</li>
<li>Solusi<br/>
menambah timer collect dengan unscaledDeltaTime supaya penambahan timer collect sesuai</li>
</ol>

</li>

<li><h2>Item Shop </h2>
Pada game ini, akan ada shop dimana pemain bisa menggunakan koin yang dihasilkannya untuk dimasukkan kedalam koleksinya dan mendapat achievement saat pemain membeli item.
</li>

<li><h2>Save & Load from local</h2>
Pada game ini, progress pemain akan tersimpan otomatis ketika pemain membuka resource baru.
</li>

<li><h2>Save & Load from Cloud</h2>
Sama halnya dengan save & load from local, namun progress pemain akan tersimpan di cloud storage.
</li>

<li><h2>Analytics</h2>
Aktivitas pemain akan tercatat.
</li>
</ol>


# Technical Design
## Class Diagram
![](https://firebasestorage.googleapis.com/v0/b/kuiship.appspot.com/o/Class%20Diagram.png?alt=media&token=4b313304-4550-4428-9a1d-0b3653c54b11)
## Activity Diagram
![](https://firebasestorage.googleapis.com/v0/b/kuiship.appspot.com/o/activity%20diagram%202.0.jpg?alt=media&token=0a4e9ec1-ccc4-4f22-98ae-53f4251c21b2)
# Administrative Data
## Cloud Storage
| Item           | Value                      | Note                      |
|----------------|----------------------------|---------------------------|
| Username/Email | jasdyavwesawe@masjdasd.com | Firebase Account Username |
| Password       | 2asdq7w9e6+1qwe            | Firebase Account Password |
# Other Notes
