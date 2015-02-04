What might a remote object for the comet consist of?


    -- UTF-8 BS, I expect
    data Req :: * -> * where
       AsyncSend :: ByteString -> Req ()
       SyncSend :: ByteString -> Req ByteString
       Callback :: (BS -> IO a) -> Req ()


