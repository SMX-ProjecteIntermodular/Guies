# Usar Imgur per inserir imatges als vostres repositoris

## Introducció

Tot i que GitHub permet pujar imatges directament als repositoris, és recomanable utilitzar serveis externs com Imgur per allotjar les imatges i després inserir-les als vostres repositoris. Això ajuda a mantenir el vostre repositori més lleuger, millorant la velocitat de càrrega, sobretot en casos on hi ha moltes imatges o imatges de gran mida.

## Què és Imgur?

[Imgur](https://imgur.com/) és un servei gratuït d'allotjament d'imatges que permet pujar i compartir imatges fàcilment. És molt utilitzat per la seva simplicitat i rapidesa, i ofereix una URL directa per a cada imatge, la qual podeu utilitzar per inserir-la en documents, pàgines web o repositoris.

<figure>
  <img src="https://i.imgur.com/ZmKdibE.png" alt="Imgur" width="600">
  <figcaption>Figura 1: Interfície d'Imgur</figcaption>
</figure>

Imgur permet pujar les imatges per crear posts, que poden ser públics o privats. Un cop pujades les imatges, es poden compartir fàcilment com un post (amb títol i descripció) o simplement obtenir l'enllaç directe de la imatge per inserir-la en altres llocs.

## Creació d'un compte a Imgur

Per començar a utilitzar Imgur, primer heu de crear un compte. Seguiu aquests passos:

1. Visiteu [Imgur](https://imgur.com/).
2. Feu clic a "Sign Up" (Registrar-se) a la part superior dreta de la pàgina.
3. Podeu usar el vostre compte de Google (personal), Apple o crear un compte amb un correu electrònic i una contrasenya.

    <figure>
      <img src="https://i.imgur.com/Uao8UZw.png" alt="Panel personal Imgur" width="600">
      <figcaption>Figura 2: Perfil d'usuari a Imgur</figcaption>
    </figure>

## Pujar imatges a Imgur

Pujar imatges a Imgur és molt senzill. Seguiu aquests passos:

1. Seleccioneu "New post" (Nou post) la icona que hi ha just a la part superior al costat del logo de Imgur.
2. Arrossegueu i deixeu anar les imatges que voleu pujar o feu clic a "Choose Photo/Video" (Tria foto/vídeo) per seleccionar-les des del vostre dispositiu. Si pugeu simultàniament diverses imatges, Imgur les agruparà en un sol post.

    <figure>
      <img src="https://i.imgur.com/iQvvWqG.png" alt="Pujar imatges a Imgur" width="600">
      <figcaption>Figura 3: Pujar imatges a Imgur</figcaption>
    </figure>

## Inserir imatges d'Imgur als vostres repositoris

Imgur ofereix una sèrie d'opciones per compartir, ja siguin els posts o les imatges individuals, ja sigui en forma d'enllaç, codi HTML o codi Markdown. Però, per desgràcia,, no es pot fer servir l'enllaç de la pàgina web ([https://imgur.com/TzIEcvY](https://imgur.com/TzIEcvY)), ja que això no carrega el fitxer d'imatge. Es necessita l'enllaç directe a la imatge.

El procediment és el següent:

1. Seleccionem sobre la imatge l'enllaç directe (Direct Link) que ens proporciona Imgur.

    <figure>
      <img src="https://i.imgur.com/L1u84Zs.png" alt="Compartir imatge a Imgur" width="600">
      <figcaption>Figura 4: Compartir imatge a Imgur</figcaption>
    </figure>

2. D'aquests enllaç, cal quedar-se únicament amb el codi de la imatge, per exemple de l'enllaç `https://imgur.com/L1u84Zs` o bé `https://imgur.com/gallery/usant-imgur-taxpvRD#L1u84Zs` (segons el post tingui una galeria),cal quedar-se únicament amb `L1u84Zs`. Aquest codi és el que ens permetrà inserir la imatge en el nostre repositori.

3. Per inserir la imatge en un fitxer Markdown, utilitzeu la següent sintaxi:

   ```markdown
   ![Descripció de la imatge](https://i.imgur.com/L1u84Zs.png)
   ```

   Això mostrarà la imatge directament al vostre fitxer Markdown (mida original de la imatge).

   Alternativament, si volem usar el codi HTML, podem fer-ho així:

   ```html
   <figure>
    <img src="https://i.imgur.com/UaoL1u84Zs.png" alt="Compartir imatge a Imgur" width="600">
    <figcaption>Figura 4: Compartir imatge a Imgur</figcaption>
   </figure>
   ```

   Això permetrà inserir la imatge amb una mida específica (en aquest cas, 600 píxels d'amplada) i afegir una llegenda a sota de la imatge.
