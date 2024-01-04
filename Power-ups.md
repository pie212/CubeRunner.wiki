--> PowerUp.cs controls the powerup cube rotation, offset, and what power up is chosen via random range 1,3 --> to add a new power up we need to add 4 or 5 etc
--> PLayerMovement.cs    has the button to use the powerup PowerUp() function  --> controls a function in the update   passed through in the powerup function
this part of the script chooses what the numbers mean, 1,2,3 etc... 2 is not included since it is used on death 
--> in the power up canvas 
![image](https://github.com/pie212/CubeRunner/assets/56770035/3a5d6cb5-7bad-4b49-8d56-9db10737e855)
PowerupTypeUI.cs --> controls the image displayed of the powerup through update through being called from the PowerUp.cs script


in PowerUp.cs    --> updates the ui when getting an item
![image](https://github.com/pie212/CubeRunner/assets/56770035/bb580dc4-74b5-4df9-973a-5336db306145)


in PLayerMovement.cs       --> updates the ui after using item 
![image](https://github.com/pie212/CubeRunner/assets/56770035/5b814b56-0d89-4a6a-a850-ebbfd4b78ca3)


to add a new image for a new powerup
![image](https://github.com/pie212/CubeRunner/assets/56770035/34a40a11-b40d-4aaf-ba8d-381b588fdd49)
add an image corresponding to the powerup number, so you will have to create a new variable
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine.UI;
using UnityEngine;

public class PowerupTypeUI : MonoBehaviour
{
    //public Image explosion;
    public Sprite DefaultState;
    public Sprite PowerUp1;
    public Sprite PowerUp2;
    public Sprite PowerUp3;
    public Sprite PowerUp4; // added extra powerup here
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    public void UpdateUI()
    {
        if (FindObjectOfType<GameManager>().PowerUpType == 0){

        
            GetComponent<Image>().sprite = DefaultState;
            
        }
        if (FindObjectOfType<GameManager>().PowerUpType == 1)
        {
            GetComponent<Image>().sprite = PowerUp1;
        }
        if (FindObjectOfType<GameManager>().PowerUpType == 2)
        {
            GetComponent<Image>().sprite = PowerUp2;
        }
        if (FindObjectOfType<GameManager>().PowerUpType == 3)
        {
            GetComponent<Image>().sprite = PowerUp3;
        }
        if (FindObjectOfType<GameManager>().PowerUpType == 4)      // added extra powerup here
        {
            GetComponent<Image>().sprite = PowerUp4;               // added extra powerup here
        }
        
        
    }
}
```
Finally then attach the sprite in the inspector

