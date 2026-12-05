# Campi Integrati

**Italiano** · [English](#english)

Ambiente di lavoro per la ricostruzione di *Campi Integrati* di Franco Evangelisti (Studio sperimentale della Radio polacca, Varsavia, 1959). Comprende la generazione dei materiali dagli appunti autografi, la riverberazione, la partitura di montaggio, l'ascolto e il render con Csound.

Luca Bimbi. Versione 1.2.1 dell'applicazione, 5 dicembre 2026.

## Manuali

| File | Contenuto |
| --- | --- |
| [Campi Integrati - manuale.pdf](Campi%20Integrati%20-%20manuale.pdf) | Manuale d'uso dell'applicazione. |
| [Campi Integrati - manuale tecnico.pdf](Campi%20Integrati%20-%20manuale%20tecnico.pdf) | Manuale tecnico di riferimento. Formati dei file, calcoli dei generatori e del riverbero, partitura di montaggio, render, riga di comando. |

I manuali sono in italiano.

## Esempi

La cartella [esempi](esempi) contiene un export della partitura e quattro render audio fatti con l'applicazione.

| File | Contenuto |
| --- | --- |
| [partitura con sonogramma.pdf](esempi/partitura%20con%20sonogramma.pdf) | Le sette pagine della partitura di montaggio, esportate dall'applicazione con il sonogramma del render quadrifonico, una riga per canale. |
| [statico - onda quadra RC.wav](esempi/statico%20-%20onda%20quadra%20RC.wav) | Rumore statico, modulazione per impulsi con fronti RC. |
| [statico - modulazione per impulsi algoritmica.wav](esempi/statico%20-%20modulazione%20per%20impulsi%20algoritmica.wav) | Rumore statico, modulazione per impulsi con profilo algoritmico. |
| [statico - taglio del nastro a 45 gradi.wav](esempi/statico%20-%20taglio%20del%20nastro%20a%2045%20gradi.wav) | Rumore statico, inviluppo da taglio del nastro a 45 gradi. |
| [modello del rumore - onda quadra RC.wav](esempi/modello%20del%20rumore%20-%20onda%20quadra%20RC.wav) | Modello del rumore, modulazione per impulsi con fronti RC. Il sonogramma del PDF viene dal render quadrifonico degli stessi materiali. |

I file audio sono render stereofonici della partitura, 81 secondi, 44,1 kHz, 16 bit. Cambiano la sorgente di rumore e l'inviluppo degli impulsi, che si scelgono nella finestra dei generatori.

## Applicazione

L'applicazione si scarica dalla pagina [Releases](../../releases). È distribuita in forma compilata. Ogni zip contiene l'applicazione e i suoi file di lavoro. Le voci «Source code» della stessa pagina sono aggiunte da GitHub e contengono i soli file di questa pagina, cioè README, licenze, manuali ed esempi.

## Requisiti minimi

| Zip | Sistema operativo | Processore |
| --- | --- | --- |
| `Campi-Integrati-macOS-Apple-Silicon.zip` | macOS 14 (Sonoma) o successivo | Apple Silicon (M1 o successivo) |
| `Campi-Integrati-macOS-Intel.zip` | macOS 14 (Sonoma) o successivo | Intel a 64 bit |
| `Campi-Integrati-Windows.zip` | Windows 10 o successivo | x64 (Intel o AMD a 64 bit) |

Su tutti i sistemi servono Csound 6 a 64 bit ([csound.com/download](https://csound.com/download)) e circa 400 MB di spazio libero su disco. Csound serve per l'ascolto della partitura e per il render su file. Su Windows va installato nella cartella proposta dal suo programma di installazione.

## Primo avvio

Lo zip va scompattato in una cartella a scelta. L'applicazione resta dentro quella cartella, accanto agli altri file. Il file `LEGGIMI.txt` della cartella descrive il primo avvio e l'autorizzazione dell'applicazione, che è priva di firma.

## Licenze

L'applicazione è freeware. Si scarica e si usa gratuitamente. © 2025-2026 Luca Bimbi, tutti i diritti riservati. Le librerie di terze parti contenute nell'applicazione restano sotto le proprie licenze. I testi sono nella cartella «licenze di terze parti» di ogni zip.

I manuali sono distribuiti con licenza [Creative Commons Attribuzione - Non commerciale - Non opere derivate 4.0 Internazionale](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.it) (CC BY-NC-ND 4.0). © 2026 Luca Bimbi.

I file audio della cartella [esempi](esempi) sono distribuiti con la stessa licenza, CC BY-NC-ND 4.0. © 2026 Luca Bimbi. La licenza riguarda i file prodotti dall'autore. Non si estende ai campioni usati dall'applicazione che sono estratti da altri documenti sonori.

Il PDF della partitura con sonogramma è distribuito con la stessa licenza, CC BY-NC-ND 4.0. © 2026 Luca Bimbi.

I file audio e la partitura sono una realizzazione di *Campi integrati n. 1* (1959) di Franco Evangelisti.

Il testo completo è nel file [LICENSE.md](LICENSE.md).

---

<a name="english"></a>

# Campi Integrati

[Italiano](#campi-integrati) · **English**

A working environment for the reconstruction of Franco Evangelisti's *Campi Integrati* (Polish Radio Experimental Studio, Warsaw, 1959). It covers the generation of the sound materials from the composer's autograph notes, reverberation, the montage score, listening and rendering with Csound.

Luca Bimbi. Application version 1.2.1, 5 December 2026.

## Manuals

| File | Content |
| --- | --- |
| [Campi Integrati - manuale.pdf](Campi%20Integrati%20-%20manuale.pdf) | User manual of the application. |
| [Campi Integrati - manuale tecnico.pdf](Campi%20Integrati%20-%20manuale%20tecnico.pdf) | Technical reference manual. File formats, calculations of the generators and of the reverb, montage score, rendering, command line. |

The manuals are in Italian.

## Examples

The folder [esempi](esempi) holds an export of the score and four audio renders made with the application.

| File | Content |
| --- | --- |
| [partitura con sonogramma.pdf](esempi/partitura%20con%20sonogramma.pdf) | The seven pages of the montage score, exported from the application with the sonogram of the quadraphonic render, one row per channel. |
| [statico - onda quadra RC.wav](esempi/statico%20-%20onda%20quadra%20RC.wav) | Static noise, pulse modulation with RC edges. |
| [statico - modulazione per impulsi algoritmica.wav](esempi/statico%20-%20modulazione%20per%20impulsi%20algoritmica.wav) | Static noise, pulse modulation with the algorithmic profile. |
| [statico - taglio del nastro a 45 gradi.wav](esempi/statico%20-%20taglio%20del%20nastro%20a%2045%20gradi.wav) | Static noise, envelope from a tape cut at 45 degrees. |
| [modello del rumore - onda quadra RC.wav](esempi/modello%20del%20rumore%20-%20onda%20quadra%20RC.wav) | Noise model, pulse modulation with RC edges. The sonogram in the PDF comes from the quadraphonic render of the same materials. |

The audio files are stereo renders of the score, 81 seconds, 44.1 kHz, 16 bit. They differ in the noise source and in the pulse envelope, both chosen in the generators window.

## Application

The application is available on the [Releases](../../releases) page. It is distributed in compiled form. Each zip contains the application and its working files. The "Source code" entries on the same page are added by GitHub and contain only the files of this page, that is README, licences, manuals and examples.

## Minimum requirements

| Zip | Operating system | Processor |
| --- | --- | --- |
| `Campi-Integrati-macOS-Apple-Silicon.zip` | macOS 14 (Sonoma) or later | Apple Silicon (M1 or later) |
| `Campi-Integrati-macOS-Intel.zip` | macOS 14 (Sonoma) or later | 64-bit Intel |
| `Campi-Integrati-Windows.zip` | Windows 10 or later | x64 (64-bit Intel or AMD) |

All systems need 64-bit Csound 6 ([csound.com/download](https://csound.com/download)) and about 400 MB of free disk space. Csound is needed to play the score and to render it to a file. On Windows it must be installed in the folder proposed by its installer.

## First launch

Unzip the archive into a folder of your choice. The application stays inside that folder, next to the other files. The file `LEGGIMI.txt` in the folder (in Italian) describes the first launch and how to authorise the application, which is unsigned.

## Licences

The application is freeware. It may be downloaded and used free of charge. © 2025-2026 Luca Bimbi, all rights reserved. The third-party libraries contained in the application remain under their own licences. The texts are in the folder "licenze di terze parti" of each zip.

The manuals are distributed under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/) licence (CC BY-NC-ND 4.0). © 2026 Luca Bimbi.

The audio files in the folder [esempi](esempi) are distributed under the same licence, CC BY-NC-ND 4.0. © 2026 Luca Bimbi. The licence covers the files produced by the author. It does not extend to the samples used by the application that are excerpts from other sound documents.

The PDF of the score with sonogram is distributed under the same licence, CC BY-NC-ND 4.0. © 2026 Luca Bimbi.

The audio files and the score are a realisation of *Campi integrati n. 1* (1959) by Franco Evangelisti.

The full text is in the file [LICENSE.md](LICENSE.md).
