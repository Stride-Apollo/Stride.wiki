De voorgestelde mogelijkheden zijn:

1. C++ threading
2. Boost.Thread
3. OpenMP
4. TBB

Op basis van de ervaring van onze groep zijn er niet veel betere alternatieven beschikbaar. De eerste 2 zijn [vrij gelijkaardig](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2184.html#Goals). Aangezien sommigen onder ons al ervaring hebben met C++ threading, is er niet echt een reden om voor Boost.Thread te kiezen.

Daarnaast is er nog een belangrijke factor: de Simulator zelf is ook geparalleliseerd. Hiervoor moet zowel OpenMP als TBB ondersteund worden. De gekozen oplossing moet dus compatibel zijn met beiden, en liefst zonder code te moeten schrijven afhankelijk van de gekozen library (i.e. macros). We vatten de compatibiliteit samen in een de volgende lijst. (Het eerste niveau staat voor de library voor Simulators onderling (i.e. MR), het tweede niveau staat voor de library gebruikt binnenin een Simulator).

  * **`std::thread`**
    * **TBB**: Mixen is meestal geen probleem, Intel probeert TBB up to date te houden met de nieuwste standaard. Indien mogelijk, prefereer `std::thread`.
      * [Mixing C++11 and TBB Threads](https://goparallel.sourceforge.net/mixing-c11-tbb-threads/): TBB doet zelfs moeite om de interface van `std::thread` na te bootsen, maar daar zijn toch wat foutjes mee.
      * [TBB vs. C++11 concurrency](https://software.intel.com/en-us/forums/intel-threading-building-blocks/topic/278721): Bevestigt de conclusie hierboven. (Zie vooral de antwoorden van Intel werknemers).
    * **OpenMP**: Hier is de situatie lastiger. Er worden absoluut geen garanties gegeven. Sommigen raden aan om OpenMP te vervangen met TBB in een situatie als deze.
       * [OpenMP and C++11 multithreading](https://stackoverflow.com/questions/34316191/openmp-and-c11-multithreading): Helaas geen antwoord, maar biedt veel andere links.
       * [Can I safely use OpenMP with C++11](https://stackoverflow.com/questions/13837696/can-i-safely-use-openmp-with-c11?noredirect=1&lq=1): Samengevat: nee. OpenMP is voor HPC en niet voor algemeen threading gebruik. Veel mensen raden TBB aan.
  * **OpenMP**: Gebruik van OpenMP lijkt ons niet aangeraden voor het regelen van Simulators onderling. De focus van OpenMP ligt op HPC, en controle krijgen over de communicatie tussen de processen is lastiger. Dit blijkt ook uit sommige links van hierboven.
  * **TBB**
    * **TBB**: Vanzelfsprekend moet dit goed werken.
    * **OpenMP**: Zelfde problemen als `std::thread` en OpenMP.

