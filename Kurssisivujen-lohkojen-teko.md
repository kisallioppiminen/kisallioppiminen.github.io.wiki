## Tehtävien a,b,c -kohdat
Tehtäviin saa a,b,c kohdat niin, että kohdat ovat ympäröity suluilla numeroituna listana, ol class="a", seuraavasti

    <ol class="a">
      <li>[Tehtävä a]</li>
      <li>[Tehtävä b]</li>
      <li>[Tehtävä c]</li>
    </ol>

## Tehtävän teko, jossa sisältö piilotettu, mutta avautuu painamalla nuolta
Tehtävän lisäys onnistuu käyttämällä seuraavanlaista html-koodia. Huomioi, että `[uniikki-tehtävä-id]`:ssä ei saa käyttää välimerkkejä.

    <div class="tehtavat">

            <div class="tehtava" id="[uniikki-tehtävä-id]-ex">

                <header>
                    <h1>
                        <a data-toggle="collapse" class="collapsed" href="#[uniikki-tehtävä-id]">
                            [Tehtävän otsikko]
                        </a>
                    </h1>
                </header>

                <div id="[uniikki-tehtävä-id]" class="collapse">

                    <p>[Tehtävän sisältö]</p>

                </div>
            </div>
        </div>

## Tehtäväsetin teko, jossa tehtävät pilotettu, mutta avautuvat painamalla nuolta
Tehtäväsetin lisäys onnistuu käyttämällä seuraavanlaista html-koodia. Huomioi, että tehtäväsetin sisällä tehtävien sisältö ei ole piilotettu (ks. yllä), ja että `[uniikki-tehtäväsetti-id]`:ssä ei saa käyttää välimerkkejä.

    <div class="tehtavat">
        <div class="panel">
            <header>
                <h1>
                    <a data-toggle="collapse" class="collapsed" href="#[uniikki-tehtäväsetti-id]">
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

                    </div>
                </div>
                       [LISÄÄ TEHTÄVIÄ YLLÄOLEVAAN TAPAAN]
             </diV>

             
            <!-- Tähän loppui piilotus -->

        </div>
    </div>

## Määritelmän teko
Määritelmän lisäys onnistuu käyttämällä seuraavanlaista html-koodia.

    <div class="definition">
      <h3>MÄÄRITELMÄ</h3>
      <p>[Sisältö]</p>
    </div>

## Teoreeman teko
Teoreeman lisäys onnistuu käyttämällä seuraavanlaista html-koodia.
  
    <div class="theorem">
      <h3>TEOREEMA</h3>
      <p>[Sisältö]</p>
      <div class="proof">
         Todistus: [sisältö]
      </div>
    </div>

## Tavoitelaatikon teko
Tavoitelaatikon lisäys onnistuu käyttämällä seuraavanlaista html-koodia.
  
    <div class="objective">
      [sisältö]
    </div>