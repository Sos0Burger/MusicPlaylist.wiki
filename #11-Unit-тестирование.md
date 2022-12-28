# **Тестирование класса MusicFile**

![](https://sun9-86.userapi.com/impg/__gmC7fAa2tvMhguvk3d4D_ohwgG7gXCwh6vsw/gMYFhxuUlwc.jpg?size=797x261&quality=96&sign=eaa0b549b419c4b610742c5dd6539e00&type=album)

```

class MusicFileTest{
    MusicFile musicFile;

    @BeforeAll
    static void initJfxRuntime() {
        Platform.startup(() -> {});
    }

    @BeforeEach
    void initTest() {
        musicFile = new MusicFile(new File("C:/Users/Ixor/Music/01-Carry-Me-Away-_Extended-Mix_.mp3"));
    }

    @Test
    void getArtist() {
        musicFile.mediaPlayer.setOnReady(new Runnable() {
            @Override
            public void run() {
                String artist = musicFile.getArtist();
                Assertions.assertEquals("lapix", artist);
            }
        });
    }

    @Test
    void getLength() {
        musicFile.mediaPlayer.setOnReady(new Runnable() {
            @Override
            public void run() {
                String length = musicFile.getLength();
                System.out.println(length+"\n");
                Assertions.assertEquals("4:01",length);
            }
        });

    }

    @Test
    void getTitle() {
        musicFile.mediaPlayer.setOnReady(new Runnable() {
            @Override
            public void run() {
                String title = musicFile.getTitle();
                Assertions.assertEquals("Carry me away", title);
            }
        });

    }
}

```
