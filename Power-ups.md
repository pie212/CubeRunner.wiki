INFO

1. PowerUp.cs controls the powerup cube rotation, offset, and what power up is chosen via random range 1,3 --> to add a new power up we need to add 4 or 5 etc
2. PLayerMovement.cs    has the button to use the powerup PowerUp() function  --> controls a function in the update   passed through in the powerup function
this part of the script chooses what the numbers mean, 1,2,3 etc... 2 is not included since it is used on death 
3. in the power up canvas 
![image](https://github.com/pie212/CubeRunner/assets/56770035/3a5d6cb5-7bad-4b49-8d56-9db10737e855)
PowerupTypeUI.cs --> controls the image displayed of the powerup through update through being called from the PowerUp.cs script


in PowerUp.cs    --> updates the ui when getting an item
![image](https://github.com/pie212/CubeRunner/assets/56770035/bb580dc4-74b5-4df9-973a-5336db306145)


in PLayerMovement.cs       --> updates the ui after using item 
![image](https://github.com/pie212/CubeRunner/assets/56770035/5b814b56-0d89-4a6a-a850-ebbfd4b78ca3)

HOW TO ADD A NEW POWERUP

In this example we will be adding a 4th powerup

to add a new image for a new powerup
![image](https://github.com/pie212/CubeRunner/assets/56770035/34a40a11-b40d-4aaf-ba8d-381b588fdd49)
add an image corresponding to the powerup number, so you will have to create a new variable
![image](https://github.com/pie212/CubeRunner/assets/56770035/34a40a11-b40d-4aaf-ba8d-381b588fdd49)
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


Then in PowerUp.cs
1. Change the PowerUpChoose to Random.Range(1, maximum powerups +1) so if we have 4 powerups we would do Random.Range(1,5)
```
void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.tag == "Player")
        {
            PowerUpChoose = Random.Range(1,5); //Random.Range(1, 2);
            Debug.Log(PowerUpChoose);
             
            if (PowerUpChoose == 1){           // explosion boom
                
                FindObjectOfType<GameManager>().PowerUpType = 1;
            }
            if (PowerUpChoose == 2){      // Extra lifey
               
                FindObjectOfType<GameManager>().PowerUpType = 2;
            }
            if (PowerUpChoose == 3)     // scrooge mcduck
            {
                
                FindObjectOfType<GameManager>().PowerUpType = 3;
                
                
            }
            if (PowerUpChoose == 4)     // custom powerup
            {
                
                FindObjectOfType<GameManager>().PowerUpType = 4;
                
                
            }
```

Then finally we need to change what the powerup does when we press it.

In PLayerMovement.cs

```
private void PowerUp(InputAction.CallbackContext context)
    {
        // JPOWER = true;         //power up
        if (Gamemanager.PowerUpType == 1)
            {
            kaboomeffect.Play();
            KaboomRadius.enabled = true;
            Gamemanager.PowerUpType = 0;
            // 2 is not included since it is a health one and does not need to be pressed
            }
        if (Gamemanager.PowerUpType == 3)
            {
                
            ImportantVariables.Money += 1;                // chooses how much money u get when using money power up 
            Gamemanager.PowerUpType = 0;
            }
        if (Gamemanager.PowerUpType == 4){
          // write logic here for the powerup, this could reference other scripts etc...
          Gamemanager.PowerUpType = 0;
       }
        powerUpTypeUI = FindObjectOfType<PowerupTypeUI>();
        powerUpTypeUI.UpdateUI();
```