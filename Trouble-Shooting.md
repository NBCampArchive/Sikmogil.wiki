### 2.1.0 Performance: App Completeness

> 앱 심사 배포 중 발생한 리젝 사유
> 
- 문제점
    - 앱 심사에서 TestFlight에서 정상 작동 중인 로그인 기능이 작동하지 않는다는 이유로 리젝
- 시도한 방법
    - GCP 방화벽 설정 확인
    - 해외 IP 차단 가능성 염두 VPN을 활용하여 해외 IP로 앱 테스트
- 해결 방법
    - 기존에 사용중이던 URL [[duckdns.org](http://duckdns.org/)](http://duckdns.org) 가 보안성 문제로 차단 URL일 수 도 있겠다는 생각으로 가비아에서 도메인 구매 후, 도메인 변경 후 재배포

<br/>

### UITabBarController 설정 문제

- 문제점
    - BottomTabBar용도로 사용하는 TabBarController의 마지막 인덱스로 이동 시 BarTintColor가 변경되는 상황
- 해결 방법
    - iOS 15이상 버전에서 스크롤에 따른 탭바 색상 변경이 된다는 사실을 인지 스크롤 관련 설정을 추가해줌으로 해결
    
    ```jsx
    if #available(iOS 15.0, *) {
        tabBar.scrollEdgeAppearance = tabBar.standardAppearance
    }
    ```

 <br/>   

### 한번에  여러 화면 이동

> 버튼 한번에 다른 탭에 있는 여러화면을 이동해야하는 문제
> 
- 문제점
    - 탭바 다른 인덱스의 하위뷰에 하위뷰로 이동을 해야하는 상황 중 뷰모델을 전달하는 과정에서 이슈 발생
- 해결 방법
    - UITabBarController에 탭 인덱스 이동 및 하위 뷰로 이동하는 코드를 작성 A뷰에 선언되어 있는 뷰모델을 B 화면으로 전달함으로 데이더 전달 해결
    
    ```jsx
    //MARK: - 목표 수정 화면으로 이동
    func moveToProfileAndGoalSetting() {
        self.selectedIndex = 3
        
        if let navController = self.viewControllers?[3] as? UINavigationController {
            let settingVC = SettingsViewController()
            settingVC.hidesBottomBarWhenPushed = true
            
            let goalSettingVC = GoalSettingsViewController()
            goalSettingVC.viewModel = settingVC.viewModel
            navController.pushViewController(settingVC, animated: false)
            navController.pushViewController(goalSettingVC, animated: true)
        }
    }
    ```

 <br/> 

### 페이징 처리를 통한 데이터 로드

> 페이징 처리 중 원하는 데이터가 중복으로 요청되는 문제
> 
- 문제점
    - 컬렉션뷰의 데이터를 비동기 방식으로 요청하고 업데이트 하는 과정에서 마지막 페이지의 데이터가 중복으로 표현되는 문제가 발생
- 해결 방법
    - 데이터 로드가 완료될 때마다 isFetching 플래그를 업데이트하여 데이터 중복 요청 방지
    - 가져오는 값이 한 페이지의 데이터 개수보다 작을 경우 다음 페이지 요청을 방지
    
    ```swift
    func fetchExercisePictures(page: Int) {
        guard !isFetching else { return }
        isFetching = true
        
        ExerciseAPIManager.shared.getExercisePicture(page: page) { [weak self] result in
            guard let self = self else { return }
            self.isFetching = false
            
            switch result {
            case .success(let data):
                DispatchQueue.main.async {
                    if page == 0 {
                        self.exerciseAlbum = data
                    } else {
                        self.exerciseAlbum?.pictures.append(contentsOf: data.pictures)
                    }
                    self.currentPage = page
    
                    // 데이터가 10개 미만이면 더 이상 페이지네이션하지 않음
                    if data.pictures.count < self.itemPerPage {
                        self.isFetching = true
                    }
                }
            case .failure(let error):
                print("운동 이미지 fetch 실패: \(error)")
            }
        }
    }
    ```

<br/>    

### 네트워크 요청과 UI업데이트 싱크

> 네트워크 요청이 완료되지 않은채 UI를 업데이트해 수정사항이 반영되지 않는 문제
> 
- 문제점
    - 네트워크 작업이 완료되기전 UI 가 먼저 업데이트 되는 문제
- 해결 방법
    - DispatchQueue.main.async를 사용해 백그라운드에서 비동기 작업이 완료된 후 UI를 업데이트하도록 수정
    
    ```swift
    extension DietAlbumViewController: UIImagePickerControllerDelegate {
        func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) {
            if let image = info[.originalImage] as? UIImage {
                viewModel.saveImage(image) { [weak self] result in
                    switch result {
                    case .success:
                        DispatchQueue.main.async {
                            self?.albumCollectionView.reloadData()
                            if let lastItemIndex = self?.viewModel.savedDietImages.count {
                                let indexPath = IndexPath(item: lastItemIndex - 1, section: 0)
                                self?.albumCollectionView.scrollToItem(at: indexPath, at: .bottom, animated: true)
                            }
                        }
                    case .failure(let error):
                        print("Failed to save image: \(error)")
                    }
                }
            }
            picker.dismiss(animated: true, completion: nil)
        }
    }
    ```