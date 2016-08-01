Ohjeita kurssisivujen tehtävien tekoon.

## Tehtävien a,b,c -kohdat
Tehtäviin saa a,b,c kohdat niin, että kohdat ovat ympäröity suluilla numeroituna listana, ol class="a", seuraavasti

    <ol class="a">
      <li>[Tehtävä a]</li>
      <li>[Tehtävä b]</li>
      <li>[Tehtävä c]</li>
    </ol>

## Tehtävä, jossa sisältö piilotettu, mutta avautuu painamalla nuolta
Tehtävän lisäys onnistuu käyttämällä seuraavanlaista html-koodia. Huomioi, että `[uniikki-tehtävä-id]`:ssä ei saa käyttää välimerkkejä.

    <div class="tehtavat">

            <div class="tehtava" id="[uniikki-tehtävä-id]-ex">

                <header>
                    <h1>
                        <a data-toggle="collapse" class="collapsed" data-target="#[uniikki-tehtävä-id]">
                            [Tehtävän otsikko]
                        </a>
                    </h1>
                </header>

                <div id="[uniikki-tehtävä-id]" class="collapse">

                    <p>[Tehtävän sisältö]</p>

                </div>
            </div>
        </div>

## Tehtävä vastauksella, jossa sisältö piilotettu, mutta avautuu painamalla nuolta
Kuten yllä, mutta vastaus-lohkot lisätty. Huomioi, että `[uniikki-tehtävä-id]`:ssä ja `[uniikki-vastaus-id]`:ssä ei saa käyttää välimerkkejä.

    <div class="tehtavat">

            <div class="tehtava" id="[uniikki-tehtävä-id]-ex">

                <header>
                    <h1>
                        <a data-toggle="collapse" class="collapsed" data-target="#[uniikki-tehtävä-id]">
                            [Tehtävän otsikko]
                        </a>
                    </h1>
                </header>

                <div id="[uniikki-tehtävä-id]" class="collapse">

                    <p>[Tehtävän sisältö]</p>

                    <h2>
                        <a data-toggle="collapse" class="collapsed" data-target="#[uniikki-vastaus-id]">
                            Vastaus
                        </a>
                    </h2>

                    <div id="[uniikki-vastaus-id]" class="collapse">

                         <p>[Vastauksen sisältö]</p>

                     </div>
                </div>
            </div>
        </div>

## Tehtäväsetti, jossa tehtävät vastauksella pilotettu, mutta avautuvat painamalla nuolta
Tehtäväsetin lisäys onnistuu käyttämällä seuraavanlaista html-koodia. Huomioi, että tehtäväsetin sisällä tehtävien sisältö ei ole piilotettu (ks. yllä), ja että `[uniikki-tehtäväsetti-id]`:ssä ei saa käyttää välimerkkejä.

    <div class="tehtavat">
        <div class="panel">
            <header>
                <h1>
                    <a data-toggle="collapse" class="collapsed" data-target="#[uniikki-tehtäväsetti-id]">
                        TEHTÄVÄSETTI [tai mahdollinen muu otsikko]
                    </a>
                </h1>
            </header>
            <div id="[uniikki-tehtäväsetti-id]" class="collapse">
                <!-- Tästä alkaa piilotus -->

                <div class="tehtava" id="[uniikki-tehtävä-id]-ex">
                    <header>
                        <h1>
                            	<a href="#[uniikki-tehtävä-id]">
                                [Tehtävän 1 otsikko]
                                </a>
                        </h1>
                    </header>

                    <div id="[uniikki-tehtävä-id]">
                        <p> [Tehtävän 1 sisältö] </p>
                    <h2>
                        <a data-toggle="collapse" class="collapsed" data-target="#[uniikki-vastaus-id]">
                            Vastaus
                        </a>
                    </h2>

                    <div id="[uniikki-vastaus-id]" class="collapse">

                         <p>[Vastauksen sisältö]</p>

                     </div>

                    </div>
                </div>

                     <div class="tehtava" id="[uniikki-tehtävä-id]-ex">
                    <header>
                        <h1>
                            	<a href="#[uniikki-tehtävä-id]">
                                [Tehtävän 2 otsikko]
                                </a>
                        </h1>
                    </header>

                    <div id="[uniikki-tehtävä-id]">
                        <p> [Tehtävän 2 sisältö] </p>
                    <h2>
                        <a data-toggle="collapse" class="collapsed" data-target="#[uniikki-vastaus-id]">
                            Vastaus
                        </a>
                    </h2>

                    <div id="[uniikki-vastaus-id]" class="collapse">

                         <p>[Vastauksen sisältö]</p>

                     </div>

                    </div>
                </div>
                       [LISÄÄ TEHTÄVIÄ YLLÄOLEVAAN TAPAAN]
             </diV>

             
            <!-- Tähän loppui piilotus -->

        </div>
    </div>