画像の背景透明化コマンド例:

`$ convert imgs/TSink.png -fuzz 10% -transparent black out.png`

上書きの場合は mogrify

`$ mogrify imgs/CSkull*.png -fuzz 10% -transparent black`

