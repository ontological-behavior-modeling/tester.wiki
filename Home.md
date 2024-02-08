![](https://www.plantuml.com/plantuml/svg/XKzDImD13BtlhzXZXRO37dkG-e5Gi7XH44gHx6pS3MOcIoPZzT_RbPRjgj1JoCjxB-yjau5Q3bnq-qcUEeXMFYVKLJJKD_1ORZQjMPSMpaaqOMd80yygRE63H6T1QcIApRmXQtCr9t66oL0TrjarOEXRrvYIaoeuKuY9mKGTCCkNomcLZh_SwFEyjS3RRJ6ECxig7s_MB-lLvNLli2WZxaR8P2VwJh5vhKalYjDBhtsIGNPSnee3s9DFgFyG3xJ1T93-2ZbEqLz7dOfp5RqY6FuizyGu-GpKpsaPWE8jGqhJKh9rsNhuR-a7yS1tfEXDTEytSCybMsAiS-1l)

<!-- Link to edit sequence diagram (This will change if the plantuml is changed) https://www.plantuml.com/plantuml/uml/SoWkIImgAStDuGejJYtop2j9BKfBJ4vLqBLJy7VoZV3rD7BCoSclj5B8Ior74T4epo_ApinBZq_9BDBaGfO1wGt9HsW3SJ1r00LXYf6KOb48LOOm5A4LpP4mLo1aKVp4HSYBoKMfYIMfO8vRPawgHaLk9eZMKSXDpCnppaaiBjPHo2yjAIWj0GbZUjedFpannoMpA3Mv9B-eqWf9BI6NEQJcfG3Z0000 -->



Welcome to the tester wiki!

![example-uml](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ontological-behavior-modeling/tester/main/puml/seq.puml)




```mermaid
%%{init: {'theme':'dark'}}%%
sequenceDiagram
    participant UserInterface
    participant OBMXMI2Alloy
    participant ToAlloy
    participant Alloy
    participant LocalDirectory
    UserInterface ->> OBMXMI2Alloy: new OBMXMI2Alloy(working_dir)
    Note over UserInterface,OBMXMI2Alloy: <a href="www.google.com">www.google.com</a>
    OBMXMI2Alloy ->> ToAlloy: new ToAlloy(working_dir)
    ToAlloy ->> Alloy: new Alloy(working_dir)
    Alloy -->> ToAlloy:reply
    ToAlloy -->> OBMXMI2Alloy:reply
    OBMXMI2Alloy -->> UserInterface:reply

    UserInterface ->> OBMXMI2Alloy: createAlloyFile(xmiFile, mainClass, outputFile)
    OBMXMI2Alloy ->> LocalDirectory: outputFile
    OBMXMI2Alloy -->> UserInterface:reply
```