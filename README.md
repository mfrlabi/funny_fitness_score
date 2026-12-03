# funny_lidar_slam fitness_score


At first, you need to publish the fitness_score as a ros2 topic

    ros2 topic list

# Check fitness score is reasonable

    ros2 topic echo /fitness_score

# Should be 0.01 - 0.05

# Check TF is continuous

    ros2 run tf tf_echo map base_link

# Should update smoothly
