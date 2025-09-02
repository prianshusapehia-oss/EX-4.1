FeePayments(
    PaymentID INT PRIMARY KEY,
    StudentID INT,
    Amount DECIMAL(10, 2),
    PaymentDate DATE
)
BEGIN;

INSERT INTO FeePayments (PaymentID, StudentID, Amount, PaymentDate)
VALUES (101, 1, 500.00, '2025-09-01');

INSERT INTO FeePayments (PaymentID, StudentID, Amount, PaymentDate)
VALUES (102, 2, 600.00, '2025-09-01');

INSERT INTO FeePayments (PaymentID, StudentID, Amount, PaymentDate)
VALUES (103, 3, 700.00, '2025-09-01');

COMMIT;
