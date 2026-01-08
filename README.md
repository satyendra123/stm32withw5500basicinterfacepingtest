Note-
step-1 copy all the socket.c, socket.h, wiznet_conf.c, wiznet_conf.h, w5500.h, w5500.c, loopback.h, loopback.c code in there respective files. means all the .h files will be in the inc and all the .c files in the src folder

step-2 open the wiznet_conf.h files and modify two things in this. first of all use w5500 in this

#ifndef _WIZCHIP_
// NOTE_LIHAN: Some sections of this code are not yet fully defined.
#define _WIZCHIP_                      W5500   // W5100, W5100S, W5200, W5300, W5500, 6300
#endif

b) aur isme ek jagah par W5500/w5500.h likha hota hai so par hum direct file upload kiye hai to hume ye change karna padta hai. hum w5500.h kewal likhenge

step-3
in the main.c write this code

#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */
#include "socket.h"
#include "w5500.h"
#include "wizchip_conf.h"
#include "loopback.h"
/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */
/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
SPI_HandleTypeDef hspi1;

UART_HandleTypeDef huart2;

/* USER CODE BEGIN PV */

wiz_NetInfo netInfo ={ .mac={0x00,0x08,0xdc,0xab,0xcd,0xef},
    		  	  	   .ip ={192,168,1,154},
  					   .sn ={255,255,255,0},
  					   .gw ={192,168,1,1},
  					   .dns = {8, 8, 8, 8}};
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_SPI1_Init(void);
static void MX_USART2_UART_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
void cs_sel(){
	 HAL_GPIO_WritePin(CS_PIN_GPIO_Port, CS_PIN_Pin, GPIO_PIN_RESET);
}

void cs_desel(){
	HAL_GPIO_WritePin(CS_PIN_GPIO_Port, CS_PIN_Pin, GPIO_PIN_SET);
}

uint8_t spi_rb(void){
	uint8_t rbuf;
	HAL_SPI_Receive(&hspi1,&rbuf,1,0xFFFFFFFF);
	return rbuf;
}

void spi_wb(uint8_t b){
	HAL_SPI_Transmit(&hspi1,&b,1,0xFFFFFFFF);
}

void wizChipInit(){
	  reg_wizchip_cs_cbfunc(cs_sel,cs_desel);
	  reg_wizchip_spi_cbfunc(spi_rb,spi_wb);
	  uint8_t bufSize[8] = {2,2,2,2,2,2,2,2};
	  wizchip_init(bufSize,bufSize);
}

uint8_t checkLinkStatus(void){
	uint8_t phycfgr = getPHYCFGR();
	if(phycfgr & PHYCFGR_LNK_ON){
		return 1;
	}
	else{
		return 0;
	}
}

void trigger_relay(void)
{
    HAL_GPIO_WritePin(RELAY_GPIO_Port, RELAY_Pin, GPIO_PIN_SET);
    HAL_Delay(300);
    HAL_GPIO_WritePin(RELAY_GPIO_Port, RELAY_Pin, GPIO_PIN_RESET);
}

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_SPI1_Init();
  MX_USART2_UART_Init();
  /* USER CODE BEGIN 2 */
  wizChipInit();
  wizchip_setnetinfo(&netInfo);

  while(checkLinkStatus()==0){
	  HAL_Delay(1000);
    print("waiting for link to be established");
  }
  print("link established, initializing w5500 ... \n");

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}
