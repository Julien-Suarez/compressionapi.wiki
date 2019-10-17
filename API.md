# API de compression T-Book

API permettant de réduire le poids des médias T-Book
  
## Sommaire  
  
  - [Configuration requise](#requirements)
  - [Installation](#installation)
    * [Configuration initiale](#configuration)
    * [Durée d’exécution du script](#scripttime)
  - [Compresser une vidéo](#compressvideo)
    * [Options](#options)
    * [Modes de compression](#compressmodes)
    * [Calculer le bitrate 2pass](#2passbitrate)

<a name="requirements"></a>
## Configuration requise
Pour les compressions vidéos `ffmpeg` doit être installé sur le serveur.  
Sur certains anciens serveurs, il est également nécessaire d'installer le codec [x264](https://packages.debian.org/jessie/x264).

<a name="installation"></a>
## Installation

Copier le fichier `compressapi.php` sur votre serveur web.

<a name="configuration"></a>
### Configuration initiale

Si `ffmpeg` est installé en tant qu'application globale (accessible de n'importe où depuis le système), il suffit d'inclure et d’instancier la classe `CompressionApi` 

```php
require_once('compressapi.php');

$api = new CompressApi();   
```

Si `ffmpeg` est installé en local (dans le cas par exemple d'une compilation manuelle), il faut indiquer le chemin vers `ffmpeg` lors de l'instanciation de la classe

```php
require_once('compressapi.php');

$api = new CompressApi('/home/tbookprod/bin/');
```

<a name="scripttime"></a>
## Durée d’exécution du script

Le ré-encodage d'une vidéo peut-être très long, il est donc impératif de s'assurer que le script PHP appelant l'API ne soit pas interrompu par le système. Ceci peut-être fait via l'option `max_execution_time` de php.ini, ou bien un appel à la fonction php [set_time_limit](https://www.php.net/manual/en/function.set-time-limit.php)

<a name="compressvideo"></a>
## Compresser une vidéo

```php
$api->compressVideo($source, $output, $options);
```

*source* : Fichier source  
*output* : Fichier de destination, optionel. Si laissé vide, le fichier source sera écrasé (sauf si l'option *overwrite* est à `n`)  
*options* : Liste des options de compression, voire [Options](#options). Si laissé vide, la compression s'effectuera avec les options par défaut, qui offrent le meilleur rapport qualité / poids.  

<a name="options"></a>
### Options

option | valeurs possible | défaut | explication  
------ | ---------------- | ------ | -----------
async | *true*, *false* | false | Permet de compresser en mode asynchrone, sans aucune valeur de retour. En asynchrone, il est impossible de connaître l'état de la compression ou bien si elle a réussie ou échouée.  
overwrite | *"y"*, *"n"* | "y" | Écraser automatiquement le fichier de destination si déjà existant  
type | *"crf"*, *"2pass"* | "crf" | Mode de compression. Voir [Modes de compression](#compressmodes)  
crf_compression | 0-51 | 23 | Facteur de compression en mode crf. Plus le chiffre est élevé, plus la compression sera importante, au détriment de la qualité. La valeur par défaut (23) représente le meilleur rapport qualité / poids  
crf_preset | *"ultrafast"*, *"superfast"*, *"veryfast"*, *"faster"*, *"fast"*, *"medium"*, *"slow"*, *"slower"*, *"veryslow"* | *"medium"* | Ressources systèmes allouées à la compression en mode crf. Plus la compression est rapide, plus le fichier résultant sera lourd. Il est fortement déconseillé d'utiliser d'autres valeurs que *fast*, *medium*, ou *slow*.  
2pass_bitrate | - | "2000k" | Pour la méthode "2pass", le bitrate permet de contrôler le poids final du fichier. Voir [Calculer le bitrate 2pass](#2passbitrate)   
audio_type | "copy", "encode" | "copy" | Par défaut, le stream audio est copié d'un fichier à l'autre car il est inutile de le ré-encoder. Si l'audio est cependant trop lourd, il est possible de forcer un ré-encodage avec cette option   
audio_codec | "aac", "flac", "opus" | "aac" | Codec d'encodage audio  
audio_bitrate | - | "128k" | Bitrate d'encodage audio  

<a name="compressmodes"></a>
### Mode de compression

L'API offre 2 méthodes de compression, `crf` et `2pass`

* `crf`, Constant Rate Factor, est l'option par défaut et la plus utilisée. Elle offre une meilleur qualité d'image, au prix d'un contrôle plus limité sur le poids final du fichier. Il est possible de contrôler le taux de compression (`crf_compression`) et les ressources systèmes allouées à celle-ci (`crf_preset`)
* `2pass`, Two Pass ABR, est uniquement à utiliser si on veut contrôler exactement le poids final du fichier vidéo. Le résultat est généralement de moindre qualité que la compression crf. **Attention** 2pass n'est pas compatible avec tous les systèmes Linux.

<a name="2passbitrate"></a>
### Calculer le bitrate 2pass

Pour calculer le bitrate 2pass il faut faire l'opération suivante : (`poids du fichier final en Kb` / `durée en secondes`) - `bitrate audio en Ko`

Par exemple, pour une vidéo de 6 minutes (360 secondes) que l'on souhaite réduire à 50Mo (50 * 8192 = 409 600) avec un bitrate audio de 128k :   
409 600 / 360 = ~1137 k de bitrate total  
1137 - 128 = 1010.  

Il faudra donc passer `1010k` à la valeur `2pass_bitrate`

```php
require_once('compressapi.php');

$api = new CompressApi();

$options = Array(
  "type" => "2pass",
  "2pass_bitrate" => "1010k"
);

$api->compressVideo("./IDRAC_28_AUDIT_PART3_SQ4_E_V1.mp4", "./IDRAC_28_AUDIT_PART3_SQ4_E_V1_2pass.mp4", $options);
```