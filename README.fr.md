# Module Magisk ReVanced

[English](README.md) · Français

Constructeur ReVanced complet, repris du modèle [revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module) de j-hc.

Téléchargez la [dernière version compilée](https://github.com/glime32/youtube-morphe-auto/releases).

Avec les modules Magisk, utilisez [**zygisk-detach**](https://github.com/j-hc/zygisk-detach) pour détacher YouTube et YT Music du Play Store.

<details><summary><big>Fonctions</big></summary>
<ul>
 <li> Toutes les applis ReVanced, présentes et futures (y compris les projets à la même interface, comme Morphe)</li>
 <li> Mises à jour depuis l'appli</li>
 <li> Construit des modules et des APK sans root</li>
 <li> Mis à jour chaque jour avec les dernières versions des applis et des correctifs</li>
 <li> APK et modules optimisés en taille</li>
 <li> Les modules</li>
    <ul>
     <li> installent la bonne version de l'appli d'origine</li>
     <li> ne déclenchent pas la détection du root</li>
     <li> se mettent à jour depuis l'appli Magisk/KernelSU</li>
     <li> recompilent l'odex invalidé pour une utilisation plus rapide</li>
    </ul>
</ul>
</details>

## Choisir les correctifs ou corriger d'autres applis

 * Mettez une étoile au dépôt :eyes:
 * Utilisez le dépôt comme [modèle](https://github.com/new?template_name=revanced-magisk-module&template_owner=j-hc)
 * Réglez [`config.toml`](./config.toml) avec [rvmm-config-gen](https://j-hc.github.io/rvmm-config-gen/)
 * Lancez le [workflow](../../actions/workflows/build.yml) de construction
 * Récupérez modules et APK dans les [versions](../../releases)

Voir aussi [`CONFIG.md`](./CONFIG.md) (en anglais)

## Si le montage classique des modules pose problème
par exemple :
- erreur **« Reflash needed »** après un redémarrage
- alertes **« Suspicious mount detected »** des détecteurs de root

Essayez [rvmm-zygisk-mount](https://github.com/j-hc/rvmm-zygisk-mount)

## Construire chez soi
### Avec Termux
```console
bash <(curl -sSf https://raw.githubusercontent.com/j-hc/revanced-magisk-module/main/build-termux.sh)
```

### Sous Linux
```console
$ git clone https://github.com/j-hc/revanced-magisk-module --depth 1
$ cd revanced-magisk-module
$ ./build.sh
```
