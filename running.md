## home
* decide dsa dev.
* two topics for dsa.
* what to do, if break is not filled with desired thing.
    * start doing break thing.
    * continue with same or different dsa topic.
    * imp: fix permanent break timing, and dont take any just before them.
        * after lunch, expected break 30 mins. then dont take break before lunch, as due to it, a continous flow will break.
* nashte ka jugaad, for 5 days, may be sprouts etc.
___
* what to do in free time?
* what to do, when feeling sleepy?


# general approach
- start revising.
- lecture mein bhi shi se notes bnane h, wrna last mein time bhot lg jaata h,
    - i.e., unhe shi se arrange krne h.
- revision is more important then future topic coverage.
    - dont be in that mindset, that let's complete this module etc, then will revise.
- when to know, it's time for break etc: jb man baar baar end ka ya future ke liye dekhe, kitne questions aur bache h, kitna lecture aur bacha h, it's time to switch and start doing some other task.
	- may be it's best to switch.
	- for this we need to get out of mentality: chunk mein kaam krna h,
		- pattern revise kr rhe h, to jb tk pattern pura nhi hota kuch aur start nhi krenge, ya assignment kr rhe h, jb tk saare questions nhi hote tb tk kuch aur start nhi krenge, ya jb tk lecture pura nhi hoga, kuch aur nhi krenge
		- iss se faltu ki tension aur forcefully kaam krna pdta h.
		- iss se badiya to h ki, ek baar mein 2 chije rkhe, either switch between lecture-revision aur between lecture-assignment.
		- ab isse kaise manage krna h, wo sochna pdega.
		- or may be theory or easy question of next topic as break in between.
___

- improvement ka scope: reading, dry run without dry run.

# approach for phase-0
- watch lecture: 'Problem Solving with CPP'
- complete all assignments of phase-0.
- compete in contest.
- watch pending lectures.
- spaced repetition + active recall plan.

# present lecture

## types of problem
* there are generally two types of problems:
    1. Algorithm heavy: DP, Binary Search
    2. DS heavy(Simulation): Simulate 2048 game etc.
## Approach in Simulation type of problem.
    * there are two main components of it: state and transition.
    * on each transition, state changes.
## current problem
### novice approach
* define `up()`, `down()` function etc.
* but in them, there will be a lot of code duplicacy.
### better apporach
* solve it in such a way, that code reusability can be achived.
* we will be dividing problem into components, then work on them.
* state is 4*4 matrix, transition: up, down etc.
* approach: there are mainly two things to be done here:
    1. sliding functionality.
    2. generating random number.

## sliding functionality
* we can think of it as moving each row/column as per transition required, into an array, and then applying transition on that array only.
* so by this, we can have a single function to apply any transition.

### function to apply transition
* it itself have two main components.
	* sliding.
	* merging.
* it need to slide all the elements to one end, and in each step it need to decide whether the two consecutive elements can be merged or not.


## learning
* see, how important is to first divide problem into small components, instead of just start with coding, with some half solution and then stoping and thinking in between, it's better to divide problem, and address each part, and then code once and break through it.
* always implement top down.
	* will go from bigger function to smaller function.
	* assume that function is available, use it, and then later define it.
* identify core functionality, and try to see where one can resue it.


## improvement
* add whether a move is valid or not?
* improve random_populate().
* use vector
* use class or access modifiers in it.


## sample solution
```cpp
#include <bits/stdc++.h>

using namespace std;



struct Game2048{

 int board[4][4];



 //If swipe possible --- > Two possibilities ---> captive zeros or consecutive same 2 or 4

 bool captive_zeros(int arr[4]){

  int i=3;

  int j=3;

  while(j>=0){

   if(arr[j]!=0 && arr[i] == 0){

    return true;

   }

   else if(arr[j] != 0){

    i--;

    j--;

   }

   else if(arr[j] == 0){

    j--;

   }

  }

  return false;

 }



 bool consecutive_same(int arr[4]){

  int i=3;

  int j=3;

  while(j>=0){

   if(i == j){

    j--;

   }

   else if(arr[j] == arr[i] && arr[j] != 0){

    return true;

   }

   else if(arr[j] == 0){

    j--;

   }

   else if(arr[i] == 0){

    i--;

   }

   else if(arr[j] != arr[i]){

    j--;

    i--;

   }

  }

  return false;

 }



 void swipe(int arr[4]){

  int last_placed = 4;

  int can_merge = 0;

  for(int i=3;i>=0;i--){

   if(arr[i] != 0){

    if(can_merge){

     if(arr[i] == arr[last_placed]){

      arr[last_placed]*=2;

      if(i!=last_placed)

       arr[i] = 0;

      can_merge = 0;

     }

     else{

      arr[last_placed-1] = arr[i];

      last_placed--;

      if(i!=last_placed)

       arr[i] = 0;//?

      can_merge = 1;

     }

    }

    else{

      arr[last_placed-1] = arr[i];

      last_placed--;

      if(i!=last_placed)

       arr[i] = 0;//?

      can_merge = 1;

    }

   }

  }

 }



 void random_populate(){

  //Generate a random number using rand function

  //It will generate a random number 0, 1, 2 , 3, which will randomly pick a place on board and fill it

   while(1){

    int i = rand()%4;

    int j = rand()%4;

    if(board[i][j] == 0){

     int two_four = rand()%2;

     if(two_four){

      board[i][j] = 2;

     }

     else {

      board[i][j] = 4;

     }

     return;

    }

   }

 }



 void init(){

  //fill board with 0's and randomly generate 2 numbers 2 or 4 in the begininng

  for(int i=0;i<4;i++){

   for(int j=0;j<4;j++){

    board[i][j] = 0;

   }

  }

  random_populate();

  random_populate();

 }



 bool game_ended(){

  for(int i=0;i<4;i++){

   for(int j=0;j<4;j++){

    if(board[i][j] == 0){

     return false;

    }

   }

  }

  return true;

 }



 bool up(){

  bool move = false;

  for(int col=0;col<4;col++){

   int arr[4];

   for(int row=0;row<4;row++){

    arr[3-row] = board[row][col];

   }

   if(captive_zeros(arr) || consecutive_same(arr)){

    move = true;

    swipe(arr);

    //after swiping, update the col or row

    for(int row=0;row<4;row++){

     board[row][col] = arr[3-row];

    }

   }



  }

  if(move == false){

   cout<<"Can't Move"<<"\n";

   return false;

  }



  if(game_ended()){

   return false;

  }

  else{

   random_populate();

   return true;

  }

 }

 bool down(){

  bool move = false;

  for(int col=0;col<4;col++){

   int arr[4];

   for(int row=0;row<4;row++){

    arr[row] = board[row][col];

   }

   if(captive_zeros(arr) || consecutive_same(arr)){

    move = true;

    swipe(arr);

    //after swiping, update the col or row

    for(int row=0;row<4;row++){

     board[row][col] = arr[row];

    }

   }

  }

  if(move == false){

   cout<<"Can't Move"<<"\n";

   return false;

  }



  if(game_ended()){

   return false;

  }

  else{

   random_populate();

   return true;

  }

 }

 bool left(){

  bool move = false;

  for(int row=0;row<4;row++){

   int arr[4];

   for(int col=0;col<4;col++){

    arr[3-col] = board[row][col];

   }

   if(captive_zeros(arr) || consecutive_same(arr)){

    move = true;

    swipe(arr);

    //after swiping, update the col or row

    for(int col=0;col<4;col++){

     board[row][col] = arr[3-col];

    }

   }

  }

  if(move == false){

   cout<<"Can't Move"<<"\n";

   return false;

  }



  if(game_ended()){

   return false;

  }

  else{

   random_populate();

   return true;

  }

 }

 bool right(){

  bool move = false;

  for(int row=0;row<4;row++){

   int arr[4];

   for(int col=0;col<4;col++){

    arr[col] = board[row][col];

   }

   if(captive_zeros(arr) || consecutive_same(arr)){

    move = true;

    swipe(arr);

    //after swiping, update the col or row

    for(int col=0;col<4;col++){

     board[row][col] = arr[col];

    }

   }

  }

  if(move == false){

   cout<<"Can't Move"<<"\n";

   return false;

  }



  if(game_ended()){

   return false;

  }

  else{

   random_populate();

   return true;

  }

 }



 bool won(){

  for(int i=0;i<4;i++){

   for(int j=0;j<4;j++){

    if(board[i][j] == 2048){

     cout<<"You Win!"<<"\n";

     return true;

    }

   }

  }

 }



 void print(){

  for(int i=0;i<4;i++){

   for(int j=0;j<4;j++){

    cout<<board[i][j]<<" ";

   }

   cout<<endl;

  }

  return;

 }



};

int main(){

  srand(time(0));//This will every time generate a new random number

  Game2048 mygame;

  mygame.init();

  mygame.print();

  while(1){

   char ch;

   cin>>ch;

   if(ch == 'U'){

    mygame.up();

   }

   else if(ch == 'D'){

    mygame.down();

   }

   else if(ch == 'L'){

    mygame.left();

   }

   else if(ch == 'R'){

    mygame.right();

   }

   else if(mygame.game_ended()){

    cout<<"Game Over!"<<"\n";

    break;

   }

   else if(mygame.won()){

    break;

   }

   else if(ch == 'T'){

    //terminate the game in between

    break;

   }

   else{

    cout<<"Invalid Move"<<"\n";

   }

   mygame.print();

  }



  return 0;



}
```