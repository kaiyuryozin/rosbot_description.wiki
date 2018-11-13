# Welcome to the rosbot_description wiki!
* rosbot_description
ROSと統合されたGazeboのURDFモデル。
## 1. Using the package.
* 1.パッケージを使用する。
### 利用可能な.shファイルの説明：
`run_gazebo.sh` - すべてのgzserver、gzclient、rviz、roscore、およびrosmasterプロセスを強制終了します。  
　ROSbotモデルと動作環境を持つRunnigガゼボは、/rosbot_gazebo/launch/rosbot_world.launchに定義されています。
`run_rviz.sh` - 実装されたパラメータを使用してRunnig起動ファイルrunnig Rvizを実行します。
`run_nav.sh` - 既に作成されたマップと "移動ベース"ノードを含むRunnig起動ファイル。
`run_teleop.sh` - ロボットの制御を可能にするRunnig teleop_twist_keyboard。
## 2. Tips
* 2.ヒント  

レーザースキャンに問題がある場合は、専用のグラフィックカードがない（または適切なドライバがない）ことを意味します。  
そうであれば、`/rosbot_description/urdf/rosbot_gazebo`ファイルでいくつか変更する必要があります：

Find！<！ - GPUを使用してGPUコメントRpLidarを使用できない場合、CPU gazeboプラグインを使用してRpLidarのコメントを外してください。次のように<gazebo>から</ gazebo>まで<！ - - >を使ってGPUを使って次のcoment RpLidarを実行します：
```
<!-- gazebo reference="rplidar">
  <sensor type="gpu_ray" name="head_rplidar_sensor">
    <pose>0 0 0 0 0 0</pose>
    <visualize>false</visualize>
    <update_rate>40</update_rate>
    <ray>
      <scan>
        <horizontal>
          <samples>720</samples>
          <resolution>1</resolution>
          <min_angle>-3.14159265</min_angle>
          <max_angle>3.14159265</max_angle>
        </horizontal>
      </scan>
      <range>
        <min>0.2</min>
        <max>30.0</max>
        <resolution>0.01</resolution>
      </range>
      <noise>
        <type>gaussian</type>
        <mean>0.0</mean>
        <stddev>0.01</stddev>
      </noise>
    </ray>
    <plugin name="gazebo_ros_head_rplidar_controller" filename="libgazebo_ros_gpu_laser.so">
      <topicName>/rosbot/laser/scan</topicName>
      <frameName>rplidar</frameName>
    </plugin>
  </sensor>
</gazebo -->
```
<！ - - >を削除するCPUプラグインを使用してRpLidarのコメントを外します。

レーザースキャンを見えるようにしたい場合：

<visualize> false </ visualize>
に：

<visualize> true </ visualize>
同じプラグインで

## 3. Tutorials
* 3.チュートリアル
### Creating, saving and loading the Map
* 地図の作成、保存、読み込み
以下のコマンドを実行します。 Teleopを使用してロボットを移動させ、正確で徹底した地図を作成します。

第1ターミナルで、ガゼーボの世界を立ち上げます
```
roslaunch rosbot_gazebo rosbot_world.launch
```
第2ターミナルで、地図ビルディングを開始する
```
roslaunch rosbot_navigation gmapping_demo.launch
```
ターミナル3でrvizを起動し、次のパラメータを設定します。
```
roslaunch rosbot_description rosbot_rviz_gmapping.launch
```
第4ターミナルで、teleopを開始して地図を作成する
```
roslaunch rosbot_navigation rosbot_teleop.launch
```
ターミナル5で、マップをいくつかのファイルパスに保存します。
```
rosrun map_server map_saver -f ~/ros_workspace/src/rosbot_description/src/rosbot_navigation/maps/test_map
```
保存されたマップの読み込みを可能にするには、以前のすべての端末を閉じて、以下のコマンドを実行する必要があります。  
ロードされたら、rvizを使用して2D Nav Goalを設定すると、ロボットは指定された位置に自発的に遭遇します。  
第1ターミナルで、Gazeboの世界を起動します
```
roslaunch rosbot_gazebo rosbot_world.launch
```
第2ターミナルで、地図ビルディングを開始する
```
roslaunch rosbot_navigation amcl_demo.launch
```
第3ターミナルでrvizを起動する
```
roslaunch rosbot_description rosbot_rviz_amcl.launch
```
