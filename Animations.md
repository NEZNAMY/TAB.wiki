## Creating
File: animations.yml

Here you can configure animations frame by frame.

Every animation has it's name, which you can choose freely and then use anywhere using %animation:NameOfAnimation%.

Animation's speed is determined by it's change-interval, which means how often (in milliseconds) will it move into the next line. Shouldn't be lower than 50 milliseconds because it would try to change faster than lowest possible refresh interval of 1 tick ( = 50 milliseconds), which will result in lines being skipped. For the same reason it should be divisible by 50 as well (or your refresh interval of header/footer/wherever you use it if it's higher).

For the actual text, put all frames into list called texts. They will appear in the same order you put them into the list, unless you do the mistake explained above.

Example:
```animations:  
  Welcome:  #this is name of the animation
    change-interval: 400  #this is refresh interval of the animation in milliseconds
    texts:  #the frames of animation
      - "&7&lW_"  
      - "&7&lW_"  
      - "&7&lWe_"  
      - "&7&lWel_"  
      - "&7&lWelc_"  
      - "&7&lWelco_"  
      - "&7&lWelcom_"  
      - "&7&lWelcome_"  
      - "&7&lWelcome_"  
      - "&7&lWelcome_"  
      - "&7&lWelcome_"  
      - "&7&lWelcom_"  
      - "&7&lWelco_"  
      - "&7&lWelc_"  
      - "&7&lWel_"  
      - "&7&lWe_"  
      - "&7&lW_"  
      - "&7&lW_"
```
## Usage
To use this animation, we will use %animation:Welcome%. It refreshes every 400 milliseconds, which is 2,5 times a second and says "Welcome" in a more stylish way.

## Tips & Tricks
* Animations don't need to be fast. You can use them as a changing text in general. Take a look at default "ping-tps" animation. It switches it's content entirely every 5 seconds.
* Animations can also be used as a short alias to a long text. Just create an animation with one frame.