
- fixed merkleを動くようにする
    - structをnewする時、どのように値を渡せばよいか調べる
    - デフォルト値"\x00"*32の部分が、実際にはどのような関数を通して生成される値なのかを確認する
- utils/utilsを動くようにする
    - ethereumのutils.ecsignに相当するRustのライブラリを探す 
      https://github.com/paritytech/parity/blob/master/ethkey/src/signature.rs
      https://github.com/ethereum/pyethereum
        - v, r, s of signatureの意味
          https://ethereum.stackexchange.com/questions/15766/what-does-v-r-s-in-eth-gettransactionbyhash-mean
- root_chain/deployを動くようにする
    - __done__ Rustにおいて、realpath(__file__)に相当するものを探す
    - compile_allを動くようにする
        - compile_standardを動くようにする
            - __done__ jsonデータをコンパイルできるようにする
- child_chain/transactionを動くようにする
    - Rustで、ethereum/tools/testerに相当するものを探す
    - __done__ Rustにおいて、rlp.sedesに相当するものを探す
        - __done__ rlp.sedesを理解する
- child_chain/blockを動作させる
    - rlp.encodeの使い方を理解する（特に、第２引数）
      https://github.com/paritytech/parity/blob/master/util/rlp/src/lib.rs
- その他
    - [sha3(leaf) for leaf in leaves]のような初期化を、Rustでどのように実現するか