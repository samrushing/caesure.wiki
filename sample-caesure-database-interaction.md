
Basic interfaction with blocks and transactions:

```python
    [sam@gin ~]$ lpython -m caesure.block_db
    reading metadata...done 0.99 secs (last_block=341126)
    reading block headers...starting at pos 30177522756...(341126)done. scanned 1 blocks in 0.00 secs
    [sam@gin ~]$ lpython -i -m caesure.block_db
    reading metadata...done 1.02 secs (last_block=341126)
    reading block headers...starting at pos 30177522756...(341126)done. scanned 1 blocks in 0.00 secs
    >>> db
    <__main__.BlockDB instance at 0x7f9c5d6c1fc8>
    >>> db.last_block
    341126
    >>> db.by_num(_)
    <caesure.bitcoin.BLOCK object at 0x7f9c5d733c50>
    >>> b = _
    >>> len(b.transactions)
    1070
    >>> b.transactions[0]
    <caesure.bitcoin.TX object at 0x7f9c5d739050>
    >>> tx = _
    >>> tx.dump()
    hash: 7e1046fbd6e4776c28ed0247ec14be43068f7d22ee4e98c37c0e90d1dfbc94e0
    inputs: 1
      0 0000000000000000000000000000000000000000000000000000000000000000:4294967295 ['0x863405', '0x2f503253482f', '0x3f1ecb54', '0x37ffc01610000193', '0x57656c636f6d6520746f20746865207265616c20776f726c642e'] 0
    1 outputs
      0 25.14830802 ['OP_DUP', 'OP_HASH160', '0xa09be8040cbf399926aeb1f470c37d1341f3b465', 'OP_EQUALVERIFY', 'OP_CHECKSIG']
    lock_time: 0
    >>> tx.inputs
    [((<0000000000000000000000000000000000000000000000000000000000000000>, 4294967295L), '\x03\x864\x05\x06/P2SH/\x04?\x1e\xcbT\x087\xff\xc0\x16\x10\x00\x01\x93\x1aWelcome to the real world.', 0L)]
    >>> _[0]
    ((<0000000000000000000000000000000000000000000000000000000000000000>, 4294967295L), '\x03\x864\x05\x06/P2SH/\x04?\x1e\xcbT\x087\xff\xc0\x16\x10\x00\x01\x93\x1aWelcome to the real world.', 0L)
    >>> _[1]
    '\x03\x864\x05\x06/P2SH/\x04?\x1e\xcbT\x087\xff\xc0\x16\x10\x00\x01\x93\x1aWelcome to the real world.'
    >>> from caesure.script import parse_script
    >>> parse_script (_)
    [(0, '\x864\x05', 1), (0, '/P2SH/', 1), (0, '?\x1e\xcbT', 1), (0, '7\xff\xc0\x16\x10\x00\x01\x93', 1), (0, 'Welcome to the real world.', 1)]
    >>> tx.outputs
    [(2514830802L, 'v\xa9\x14\xa0\x9b\xe8\x04\x0c\xbf9\x99&\xae\xb1\xf4p\xc3}\x13A\xf3\xb4e\x88\xac')]
    >>> parse_script (_[0][1])
    [(2, 118), (2, 169), (0, '\xa0\x9b\xe8\x04\x0c\xbf9\x99&\xae\xb1\xf4p\xc3}\x13A\xf3\xb4e', 1), (2, 136), (3, 172, 'v\xa9\x14\xa0\x9b\xe8\x04\x0c\xbf9\x99&\xae\xb1\xf4p\xc3}\x13A\xf3\xb4e\x88\xac')]
    >>> from caesure.script import pprint_script
    >>> pprint_script (_)
    ['OP_DUP', 'OP_HASH160', '0xa09be8040cbf399926aeb1f470c37d1341f3b465', 'OP_EQUALVERIFY', 'OP_CHECKSIG']
    >>> b.prev_block
    <000000000000000000d39ac8b3541e912b8b0be53ffeee7396ae61302b5b6ab8>
    >>> db[_]
    <caesure.bitcoin.BLOCK object at 0x7f9c5d736050>
    >>> b1 = _
    >>> len(b1.transactions)
    410
    >>> b1.transactions[-1]
    <caesure.bitcoin.TX object at 0x998fd00>
    >>> tx = _
    >>> tx.dump()
    hash: 7d8da84ce1aff73410790e5823c0a6d879230183c8b1604d69e5571d1aedb5fd
    inputs: 5
      0 3c6721fc8f87a6343e9090a5c0ddd2ddf7056d5622a078f7472252340fffe6ca:0 ['', '0x3045022100ed96dd8f332d1a9f10def16f6158038e50c00dfcbbd0ba642f2d8542a4270d330220015595f85deac9ddb7925df99cd49091a31facf8ab81565715e93abd36fbcc4701', '0x3044022000e89ea67a3fd7c57f13452b14d25d25a70b3c23f253b40865962d01868ca535022013ebfaf286a0b300a319c350efdfe957d0dbcc4d2af88f423eff803c43255fd101', '0x52210398f65881d16da4510099256c6e105d8c2c13442bf5afc95817cee5350fa623ca2102b33836205614593a11a512752c44501265c81b742d0bcef3df8dc403d43d84bb52ae'] 4294967295
      1 9006cae01ff65b352e06d3eb573857c2df688b3e8d8ed30ffb66a842832ed6ea:1 ['', '0x3045022100c2ca6a273bcfea7f1b264bf0f93ed01c36f679fd9901ec6d049a3f5c9b8bc295022021036949188074554bf2771ef2c7d33be33b75b3733861fa7cf9070dadccf9c801', '0x3045022100efadbbb31fadae7db81e18d587dcc9f711572ef66a5abdff3a40eb2a4870a1ca02202940fd113cfd880530e281159e812b3d6917fee9d3b70a21cc800479b700d42101', '0x52210398f65881d16da4510099256c6e105d8c2c13442bf5afc95817cee5350fa623ca2102b33836205614593a11a512752c44501265c81b742d0bcef3df8dc403d43d84bb52ae'] 4294967295
      2 e618a597ea5c217691b47e1346a704ecdf8c9bdac74e279ec369d50c3d93f0f4:1331 ['', '0x30450221009bc228a75626573c412e8a4666959413ff4cbdc69e2f45e76940930d720635e502201aca071afecdf1d5c0725a48e9c8291736640a7a9cebe37265f0c1bdfc7a7c7c01', '0x30440220550d33ba4c0aad48e468063c06e3d0b05ed0d81021916ac6fe2ce4738fcdb80c022076987de803e707d3281780aad2d95852ace7aecd711ccf5ab9693fd17bfe083f01', '0x52210398f65881d16da4510099256c6e105d8c2c13442bf5afc95817cee5350fa623ca2102b33836205614593a11a512752c44501265c81b742d0bcef3df8dc403d43d84bb52ae'] 4294967295
      3 e929a2f69a414df7bc6d0c1e15c9dc336a985a7d7fedd773dc5c403228ed1b0f:1 ['', '0x304402202bc7b8ebf59db33f8e5f2524d7e0f4529a59278a98b992bb125d87531defb4ae022063e80faed536091fcfdf52d1d6061201c5d9aec4e033103b9ac21e0f6390406d01', '0x3045022100845c117c5e36cd0784735312a5840e37f2bfd0c0a835005b078c621d002ac31502200e6aa233a8e4363ca8e26ee10a96273be39908a36c8032b00e8eae4536cb897401', '0x52210398f65881d16da4510099256c6e105d8c2c13442bf5afc95817cee5350fa623ca2102b33836205614593a11a512752c44501265c81b742d0bcef3df8dc403d43d84bb52ae'] 4294967295
      4 2e9b18196552b6eef08c1db3092d94131d455855a5d0c983984dc8b8f4c8612d:22 ['', '0x304402205ae09a4138280c994ca0e4472477b69774578d5595c7ec9643e78bb988b174ec022053e52eaac77667674c431a75422bf86cc91147788a50855aadca0639b34c68d001', '0x3045022100bc9b1864c7049c695a5e1b5f7d0c7f50cad3120101c7824d5265b1aad85122550220659f20b8b439e59a3a3fe143a779bbe8560dbc2fcfc46d5a4d23aa5933d0155401', '0x52210398f65881d16da4510099256c6e105d8c2c13442bf5afc95817cee5350fa623ca2102b33836205614593a11a512752c44501265c81b742d0bcef3df8dc403d43d84bb52ae'] 4294967295
    2 outputs
      0 0.00040000 ['OP_DUP', 'OP_HASH160', '0xd31877d11a4287fe5fcdb7a699f1b30aa9903b54', 'OP_EQUALVERIFY', 'OP_CHECKSIG']
      1 0.00009326 ['OP_HASH160', '0x5bf03958766b1214732e38bd9da7b34a843abf43', 'OP_EQUAL']
    lock_time: 0
```

Simple analysis - count the number of OP_CHECKSIGs in all the outputs from block ``b1``


```python
    >>>
    >>> n = 0
    >>> for tx in b1.transactions:
    ...   for out in tx.outputs:
    ...     for op in pprint_script (parse_script (out[1])):
    ...       if op == 'OP_CHECKSIG':
    ...         n += 1
    ...
    >>> n
    1004
    >>>
```

Count unusual txns in the last 1000 blocks:


```python
    from caesure.webadmin import is_pubkey_tx, is_p2sh_tx, is_multi_tx, is_normal_tx
    
    def usual (tx):
        for kind in is_normal_tx, is_pubkey_tx, is_p2sh_tx, is_multi_tx:
            if kind (tx):
                return True
        return False
    
    def strange (b):
        r = []
        for i in range (1000):
            b = db[b.prev_block]
            for tx in b.transactions:
                for val, oscript in tx.outputs:
                    if not usual (parse_script (oscript)):
                        r.append (tx)
        return r
    
    r = strange (b)
    >>> len(r)
    765
    >>> r[0].dump()
    hash: f021485218ff33a6cac545952b6af01f4bb584248d51abff2238e17f358615fe
    inputs: 1
    0 ce2271c3dfe01aa3d3e1d14a40ef4924b9607e7fe1ec6e259969dbd721380f7a:1 ['0x30440220309ad1f7191cf91f1f9fcadc2eb6c850513eab35a09b9a5526226d00c90e6d69022032a1e649dc83440891768cbd94bb07d26ba4e4574c09381e23747cf33a530a7901', '0x03ad21a2ced244adb67fa4dd279a89405e3d5d98e85b2bafba94b030217b489d2b'] 4294967295
    3 outputs
      0 0.00020000 ['OP_DUP', 'OP_HASH160', '0xa589e3f7ec7ccc4a3b952c455c10636ba9529f8f', 'OP_EQUALVERIFY', 'OP_CHECKSIG']
      1 0.35231000 ['OP_DUP', 'OP_HASH160', '0xb1f5804537b52eb8c04fe45c976a9962e554e466', 'OP_EQUALVERIFY', 'OP_CHECKSIG']
      2 0.00000000 ['OP_RETURN', '0x53504b7442a8fd0458de00108fe803']
    lock_time: 0
    >>>
```

In this case it only catches txns with OP_RETURN in them.  If I add a filter for OP_RETURN, I get 0 strange txns.
