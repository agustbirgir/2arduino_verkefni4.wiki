# Verkefni 4 - I2C

## eg er með Tinkercadið en það eru nokkra villur sem eg fattaði ekki [her](https://www.tinkercad.com/things/9zjWZwTOyjG-frantic-densor-elzing/editel) 

# svör
* Hvað er átt við með samstilltum (e. synchronous) samskiptastaðli
  * samstilla er þar sem hægt er að senda gögn með hléum án clock signal
* Hver er munurinn á SDA og SCL
  * SDA Sendir gögnin til og frá meistaranum og þrælnum.
  * SCL Deilir clock signal sem húsbóndinn myndar með þrælnum
* Í Master kóðanum er línan `Wire.begin();` og í Slave kóðanum er sambærileg lína `Wire.begin(8);`.
  * Hvað þýðir talan 8 í Slave kóðanum?
    *  þetta er inn í lcd 
  * Hvað þýðir að það er engin tala í Master kóðanum
    * af því master er að fá vale frá slave