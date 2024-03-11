MQTT Gyroscope
This sends a JSON-serialized message across MQTT to control rover, defined as such:

public class GyroscopeSensorOutput
{
    public double QuatX { get; set; }
    public double QuatY { get; set; }
    public double QuatZ { get; set; }
    public double QuatW { get; set; }
    public long Timestamp { get; set; } = DateTimeOffset.Now.ToUnixTimeMilliseconds();
}
Topic definition (from settings): (MqttTopic)/(MqttTopicGyroscopeSensorOutput)

Default path: RappTORS/GyroscopeSensorOutput

The example message looks like this: {""QuatX":-0.6493909358978271,"QuatY":-0.6493909358978271,"QuatZ":-0.6493909358978271,"QuatW":-0.6493909358978271,"Timestamp":1688729381666}