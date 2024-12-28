<img width="894" alt="image" src="https://github.com/user-attachments/assets/61ab18e9-8709-47f5-a08c-5a48f0ce7447" />


<img width="542" alt="image" src="https://github.com/user-attachments/assets/3da3ecec-11fe-4f28-a47a-49700a4ee1c8" />


<img width="563" alt="image" src="https://github.com/user-attachments/assets/6416aaad-d98f-47bd-95f5-c06c59ad68bc" />


# example

aws autoscaling create-auto-scaling-group --auto-scaling-group-name "ec2_autoscaling_group" --max-size "3" --min-size "1" --desired-capacity "3" --health-check-grace-period "300" --default-instance-warmup "-1" --launch-template '{}' --availability-zone-distribution '{"CapacityDistributionStrategy":"balanced-best-effort"}' --mixed-instances-policy '{"InstancesDistribution":{"OnDemandAllocationStrategy":"lowest-price","OnDemandBaseCapacity":0,"OnDemandPercentageAboveBaseCapacity":20,"SpotAllocationStrategy":"price-capacity-optimized"},"LaunchTemplate":{"Overrides":[{"InstanceRequirements":{"VCpuCount":{"Min":1,"Max":3},"MemoryMiB":{"Min":1024,"Max":3072}}}],"LaunchTemplateSpecification":{"LaunchTemplateId":"lt-01d7e1aecf8d7e5dd","Version":"$Default"}}}' --vpc-zone-identifier "subnet-0e4cfd3e198ad9841" --desired-capacity-type "units" --health-check-type "EC2" --capacity-reservation-specification '{"CapacityReservationPreference":"default"}' 