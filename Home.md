![](https://www.plantuml.com/plantuml/png/PP3DQiD038Jl-nI2leLzYN4XfP0GqaFEwtYI2cnfgvLT2llmZVFJGdkKPlJDe5NsQ3wDGt3s0VJcI9bEQjGQehESQOjFscD0p0YbLN7ZRdAr4gwteMelcb2hFUfGdXfn_fXmU6T7QVgHfOHgPqZHyE3KVq3LDGoqszUXQb8odM_33s03EzzNQ_QNgQFcwAoI5pZif3RI9iwGtuZg6MdGBtgDS-prI0TqcNqHxXPIeHliNvyr1BOqUbYtwiXroAufh23zvMFV )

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