#Full reproducible MATLAB code 

n = 20; % No of courses
m = 12; % No of time slots
courses = {'c1', 'c2', 'c3', 'c4', 'c5', 'c6', 'c7', 'c8', 'c9', 'c10', 'c11',
'c12', 'c13', 'c14', 'c15', 'c16', 'c17', 'c18', 'c19', 'c20'};
slots = {'s1', 's2', 's3', 's4', 's5', 's6', 's7', 's8', 's9', 's10', 's11',
's12'};
% Faculty Preferences (Pij)
P = [
1 0 0 0 0 1 0 0 0 0 0 1;
0 0 1 0 0 0 0 1 0 0 0 0;
0 1 0 0 0 0 0 0 0 0 1 0;
0 0 0 0 0 0 1 0 0 0 0 0;
0 0 0 1 0 0 0 1 0 0 0 0;
0 1 0 0 1 0 0 0 0 0 1 0;
0 0 0 1 0 0 1 0 0 1 0 0;
0 0 1 0 0 1 0 0 0 0 1 0;
1 0 0 1 1 0 0 0 0 0 0 0;
0 1 0 0 0 0 0 1 0 0 0 0;
0 0 0 0 0 0 0 0 0 1 0 0;
0 0 0 0 0 1 0 1 0 0 0 1;
0 0 1 0 0 0 0 0 0 0 0 0;
0 0 0 0 1 0 1 0 1 0 0 0;
1 0 0 0 1 0 1 0 0 0 0 1;
0 1 0 0 0 0 0 0 0 1 0 0;
0 0 0 0 1 0 0 0 1 0 0 0;
1 0 0 0 0 0 1 0 0 0 0 1;
1 1 0 0 0 1 0 0 0 0 0 0;
0 0 0 1 0 0 1 0 0 0 0 0;];
rooms = 6;
room_capacity = [80 60 100 50 75 30];
enrollment = [100 58 85 30 50 80 75 45 100 30 60 80 90 50 75 90 55 35 85 70]; %
Weights for Objectives
w1 = 5;
14
w2 = 3;
w3 = 2;
w4 = 1;
% Decision Variables
x = optimvar('x', n, m, 'Type', 'integer', 'LowerBound', 0, 'UpperBound', 1);
% Objective Functions
Z1 = sum(sum((x- P).^2));
Z2 = 0;
for j = 1:m
assigned_courses = x(:,j);
total_enrollment_in_slot = sum(enrollment' .* assigned_courses);
Z2 = Z2 + (room_capacity(mod(j-1, rooms) + 1)- total_enrollment_in_slot)^2;
end
Z3 = 0;
Z4 = 0;
Z = w1*Z1 + w2*Z2 + w3*Z3 + w4*Z4;
% Constraints
Constraints = [];
for j = 1:m
Constraints = [Constraints; sum(enrollment' .* x(:,j)) <=
room_capacity(mod(j-1, rooms) + 1)];
end
for i = 1:n
Constraints = [Constraints; sum(x(i,:)) == 1];
end
% Solve the Problem
problem = optimproblem('Objective', Z, 'Constraints', Constraints);
[sol, fval, exitflag, output] = solve(problem);
timetable = zeros(n, m);
timetable(sol.x > 0.5) = 1;
% Display Timetable
disp('Course Timetable:');
disp([slots; num2cell(timetable)]);
)
