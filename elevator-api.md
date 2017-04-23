Elevator 또는 ElevatorController 클래스의 객체를 사용하여 아래 두가지 기능을 사용할 수 있다.

Elevator 객체를 사용하는 경우

    var elevator = new Elevator(0);
    elevator.call(5); // 5층 호출
    elevator.isOn(5); // 5층 버튼 활성화 여부 확인 (return true or false)


ElevatorController 객체를 사용하는 경우 (Elevator를 여러개 운영하는 경우)

    var elevator = new Elevator(0);
    var elevatorController = new ElevatorController();
    elevatorController.addElevator(elevator);

    elevatorController.call(5); // 5층 호출
    elevatorController.isOn(5); // 5층 버튼 활성화 여부 확인 (return true or false)