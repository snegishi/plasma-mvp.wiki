
- fixed merkleを動くようにする
    - structをnewする時、どのように値を渡せばよいか調べる
    - どのように"\x00"*32の部分が生成されるかを確認する
- utils/utilsを動くようにする
    - ethereumのutils.ecsignに相当するRustのライブラリを探す
- root_chain/deployを動くようにする
    - compile_allを動くようにする
        - compile_standardを動くようにする
            - __done__ jsonデータをコンパイルできるようにする